# Positioning

## Product idea

VitaeContext is career-context infrastructure for AI-assisted professional work. It helps a person build and maintain a private Career Context containing professional facts, goals, evidence, constraints, and claims to avoid.

That context becomes a reusable source of truth for focused VitaeContext skills and for any other agent or career system that can accept supplied context.

## The category

VitaeContext sits before career automation.

Many products can draft a CV, tailor an application, prepare interview material, write a message, or automate a career workflow. Those systems depend on the career information they receive. If the input is scattered, stale, incomplete, or overstated, the weakness carries into every downstream output.

VitaeContext addresses that earlier layer. It improves the input that career systems use, without requiring a specific AI provider, CV tool, application platform, or workflow.

```text
Career material
    ↓
Career Context maintained with VitaeContext
    ↓
Any agent or career system that accepts context
    ↓
CVs, applications, profiles, portfolios, messages, interviews, and other work
```

## What VitaeContext is

- A private, reusable career source of truth.
- A set of focused agent skills for grounded professional work.
- A provider- and system-agnostic context layer.
- A local Markdown-first workflow that keeps user material portable.

## What VitaeContext is not

- A replacement for every CV builder, application workflow, or career agent.
- A promise that downstream outputs will be correct, accepted, ranked, or successful.
- An automatic verifier of every user claim.
- A public profile, applicant-tracking system, or recruiting platform.

## Product architecture

**Career Context** is the compact, user-owned artifact. It holds the facts and direction that recur across career work.

**VitaeContext** is the product and skill system that helps build, maintain, and apply that context.

**VitaeGraph** is the optional deeper layer within VitaeContext. It stores detailed career material as structured local Markdown records and relationships when a compact context file is not enough.

## Audience

The primary audience is people who use AI for career work and want to stop rebuilding their history in each new conversation. The secondary audience is builders of agents and career systems who need a more reliable, user-controlled input layer.

## Proof points

Use only supported product characteristics in public communication:

- Local Markdown files remain user-controlled and portable.
- Context separates facts, goals, evidence, and boundaries.
- Focused skills adapt the same source for different professional tasks.
- Provider adapters support several agent environments.
- VitaeGraph offers an optional deeper record layer.
