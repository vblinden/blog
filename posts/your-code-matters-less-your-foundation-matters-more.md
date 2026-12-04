---
title: Your code matters less, your foundation matters more
date: December 4, 2026
description: "Now that agents write most of the code, your own code has become cheap. The code that matters most is the foundation underneath it. Why a solid framework is worth more than ever, and why I am excited that Laravel now exists for Rust and Go."
---

I have been thinking about this for a while now, and I am more and more convinced of it: the code you write yourself matters less and less. The code you build on matters more than ever.

That sounds a bit dramatic coming from me, after writing code for a living for most of my career. So let me explain what I mean.

A few years ago, writing code was the expensive part. You had to think about every line, type it out, debug it, refactor it, and maintain it. Being a good developer meant being fast and precise at producing code.

Today, I describe what I want, and an agent writes it. A handler, a migration, a form, a test, a background job. It shows up in seconds. If I do not like it, I throw it away and ask again. The code itself has become cheap. Almost disposable.

But here is the thing. The quality of what comes out depends enormously on what it is built on.

## Frameworks are the building blocks

When an agent works in a codebase built on a solid framework, it does not have to invent anything. Routing, validation, authentication, queues, migrations, mail, testing. It is all there, it is documented, and it works the same way in every project. The agent just has to put the building blocks together.

When an agent works in a codebase without that foundation, it has to build all of those basics itself. Every single time. Its own little router. Its own validation helpers. Its own half-finished auth layer. Each one slightly different from the last time, each one with its own bugs, and each one something you now have to review and maintain.

That is the difference between building a house on a concrete foundation and building it on sand while also mixing the concrete yourself.

## Stop paying tokens for the basics

There is also a very practical side to this.

Every time an agent rebuilds the basics, you pay for it. In tokens, in time, and in review effort. Writing yet another session middleware or yet another query builder is not interesting work. It is not your product. It is not what makes your application unique. It is pure waste.

A good framework is basically a giant library of decisions that have already been made, and made well, by people who thought about them for years. Every token the agent does not spend on reinventing those decisions is a token it can spend on the part that actually matters: your domain, your features, your users.

The conventions help just as much. When a framework has one obvious way to do things, the agent picks that way. The output is predictable. It looks like the rest of the codebase. A new developer, or a new agent session, can open any file and know where things are. That consistency is worth more than any clever bit of hand-written code.

## The foundation is the product now

So if code is cheap, what is not cheap?

- The conventions you build on.
- The documentation the agent can read.
- The tested, battle-hardened building blocks underneath your code.
- The ecosystem around it.

Notice that all of those are code too. Carefully written, carefully maintained code, by people who care about it a lot. Code did not stop mattering. It moved down a layer, into the foundation.

That is what a framework gives you. And that is why I think choosing your framework is now one of the most important decisions you make. More important than which patterns you prefer, more important than how clever your abstractions are. The framework sets the ceiling for how well everything on top of it turns out.

## Laravel Rust and Laravel Go

This is why I love what Laravel did this week: they released <a href="https://laravel.com/blog/introducing-laravel-for-rust" target="_blank">Laravel Rust</a> and <a href="https://laravel.com/blog/introducing-laravel-for-go" target="_blank">Laravel Go</a>.

Picking Rust or Go for a web app used to mean gluing together a router, an ORM, and everything else yourself. Now you get the same batteries-included approach Laravel is known for, with the speed and type safety of a compiled language. If an agent writes the code anyway, a compiler that catches its mistakes is a nice extra safety net.

To be fair, both are brand new, and Laravel Go is officially in beta. I would not call them battle-hardened yet. But the approach behind them is, and that is what makes me excited about where this is going.

## What this means for developers

None of this means developers do not matter. It means our job shifts. Less typing, more choosing. Less building the basics, more deciding what the basics should be.

And someone still has to read what the agent wrote. The bugs, the security holes, the slow queries, and the wrong data models all live in your application code, not in the framework. A good foundation makes that code smaller and more predictable, which makes it easier to review. It does not make reviewing optional.

So pick the right foundation, know its conventions, recognize when something is off, and keep the whole thing simple.

Your code will keep getting cheaper. The foundation will not. So build on something solid, and let the agent do the rest.
