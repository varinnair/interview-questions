# Interview Context: Multi-Source Knowledge Reasoning System

## Overall Goal

> “I want you to imagine you’re building a system over a large collection of long-form documents written by experts over time.
>
> The goal of the system is **not just to retrieve documents**, but to **help users understand how expert opinions relate, differ, and evolve over time**.
>
> Users should be able to ask high-level questions like:
>
> * What are the main viewpoints on a topic?
> * Where do experts disagree?
> * Has anyone changed their stance over time?
>
> The system needs to be:
>
> * Accurate
> * Attributable (who said what, when)
> * Fast enough for interactive use

---

## Documents (Sample Corpus)

- [Document A](docs/document-a.md)
- [Document B](docs/document-b.md)
- [Document C](docs/document-c.md)
- [Document D](docs/document-d.md)
- [Document E](docs/document-e.md)

> “Assume:
>
> * Documents are long (pages, not paragraphs)
> * Authors publish multiple times over years
> * Opinions can be nuanced and evolve”

---

## The Task

> “Your task is **not** to answer the questions directly.
>
> Your task is to **design the system** that can answer questions like the following reliably and repeatedly:
>
> 1. *What have experts said about a topic in the last few months?*
> 2. *Were there disagreements or opposing views?*
> 3. *Did anyone change their mind over time?*
>
> Walk me through:
>
> * how you would structure the system
> * what the main components are
> * and how data flows through it end-to-end.”
