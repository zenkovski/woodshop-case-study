# Case study: one system for a small firewood business

A web shop and a back office that share the same data. The customer picks wood and a delivery day,
the owner sees the order at once, plans the truck, and the stock and the invoice follow.

[![Back office: overview of the day, sales and stock](docs/overview.jpg)](https://polinkarna.vercel.app/admin.html)

**Try it: [web shop](https://polinkarna.vercel.app) · [back office](https://polinkarna.vercel.app/admin.html)** (English and Czech, CZK and EUR, works on a phone)

> **What you are looking at.** I built the original for a real Czech firewood business. This is only its public demo, with a made-up company, "Polínkárna": all customers, orders and prices are invented and nothing is sent anywhere.
> This repository describes the system. The source code is private.

## The problem

The business had an old website, and its order form did not work. So customers could order in only one way: by phone.

The calls were answered by an office assistant and the orders were kept by hand in Excel. Mistakes crept in easily, and it was hard to see what was going on.

Every call also took some working out. The price depends on the wood, the length, the amount and the distance.
Somebody had to know what was really in stock, which day the truck was free, and what still had to be invoiced.

## How we solved it

**A complete redesign, made together with the owner.** I proposed the components and the features.
The owner chose the look they liked and tuned the details from daily practice: how deliveries are really planned, what the driver needs, what customers ask about.

**A phone assistant that knows the business.** Customers were used to calling, so I connected Bob, the AI receptionist from my own product [NezmešCALL](https://nezmescall.cz).
Bob sees the live stock and has the context, personality and rules for this business, so he can take a whole order by himself.
We paid special attention to the names of people and villages, so that he does not garble them.

**The result:** instead of a messy spreadsheet, everything is clean and easy to see in one place. It works, and both the owner and I are happy with it.

## What happens with one order

```mermaid
flowchart TD
    A[Customer picks wood<br>and sees the full price] --> B[Order]
    P[Bob, the AI assistant,<br>or the owner takes a call] --> B
    B --> C[Stock is reserved]
    B --> D[WhatsApp and e-mail<br>go out by themselves]
    D --> E[Delivery gets a day<br>in the calendar]
    E --> F[Driver gets the route]
    F --> G[Delivered: stock goes down,<br>invoice is made]
```

1. The customer sees the final price with delivery before sending anything. Only a name is required in the demo.
2. The wood is reserved, so the shop stops offering what is already promised to someone else.
3. The owner drags the order to a free slot in the calendar.
4. On the day, the driver opens a route with all the stops in order.
5. After delivery the stock goes down and the invoice is made from the order, with no retyping.

## What the real version does on top of the demo

The demo sends nothing, so these parts are switched off there. In the real version they are built in,
and the owner turns the customer messages on or off in the settings.

- **New order:** the owner gets a WhatsApp message and an automatic e-mail sent through Resend.
- **Customer messages:** order received, delivery confirmed, a reminder before the delivery and a request for a review. They go by WhatsApp or e-mail, as the customer chose.
- **AI phone assistant (Bob from NezmešCALL):** answers calls in Czech, knows the current stock, prices and free delivery days, and writes the order straight into the system. The owner sees the call summary and transcript in the back office.
- **Morning summary on WhatsApp:** today's deliveries in driving order, a navigation button, what waits for an answer and what is running low.
- **Driver's route on WhatsApp:** the driver gets an efficient route for the day. The stops are ordered to save driving and still keep the promised times. The message has the address, phone, load and payment for each stop, and one link opens the navigation.
- **"Time to order again":** the customer picks a month and gets a message with the previous order ready to repeat.
- **Suspicious orders:** they are held for a check, and until then no wood is reserved and the customer gets no message.

## What it connects to

| Connection | What it is for | In the demo |
|---|---|---|
| **WhatsApp** | order alerts and the morning summary for the owner, the day's route for the driver, messages for customers | off |
| **Resend (e-mail)** | automatic e-mail with each new order, messages for customers who prefer e-mail | off |
| **AI phone assistant** | takes orders and messages by phone, day and night | off |
| **Google Calendar** | two-way: a delivery moved in Google moves in the system too | off |
| **Accounting software** | invoices are created there from the order | made-up invoices |
| **Maps** | real road distance for the delivery price, and the driver's route | made-up towns |

## How it is built

- **Front end:** plain HTML, CSS and JavaScript, no framework, so there is little to maintain.
- **Back end:** serverless functions and a small cloud database, so running costs stay low for a small firm.
- **One set of rules:** the shop and the back office calculate price, stock and free days the same way.
- **Accounts:** each person sees only what they need. A driver, for example, sees the route but not the sales.
- **The demo:** the server part is replaced by a simulation in your browser. You can break anything, nobody else sees it, and it resets after 24 hours.
- Built with Claude Code. I decided how it should work and tested the result, and the owner tuned it from practice.

## What the owner gets

- **One place for everything.** Web and phone orders, stock, deliveries and invoices are together, so nothing is copied by hand.
- **No double promises.** Stock, reserved and free amounts are separate, so the shop offers only what can still be sold.
- **Less driving.** Deliveries are planned by day, and the driver gets the stops in a sensible order.
- **The last word.** The system prepares prices, days and messages. The owner confirms.

## Could this work for another business?

The same idea fits any small firm that sells, delivers and invoices: building materials, garden supplies, furniture, rentals.
If you run one, write to me: **ahoj@nezmescall.cz** or [LinkedIn](https://www.linkedin.com/in/luk%C3%A1%C5%A1-proch%C3%A1zka-635799228/).

---

© 2026 Lukáš Procházka. All rights reserved. The text and pictures are here to read, not to reuse.
