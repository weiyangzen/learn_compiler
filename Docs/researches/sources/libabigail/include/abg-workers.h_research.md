# Research: sources/libabigail/include/abg-workers.h

Source group: `group-004733-3ab3865ca954`
Grouped report: `Docs/researches/groups/group-004733-3ab3865ca954_research.md`

## `sources/libabigail/include/abg-workers.h`
Purpose: declares a worker-thread / thread-pool abstraction for running independent tasks in parallel.

Important symbols/configuration:
- `workers::get_number_of_threads()` likely exposes hardware or configured worker count.
- `task` is the abstract work unit with pure virtual `perform()`.
- `task_sptr` uses shared ownership for scheduled work.
- `queue` is the thread-pool façade. It supports configurable worker count, optional completion notifier, task scheduling, waiting, and access to completed tasks.
- `queue::task_done_notify` is a callback functor invoked when a task completes.

Dependencies:
- Only STL memory/vector in the header; concurrency primitives are hidden behind `queue::priv`.

Integration role:
- Generic parallel execution support for libabigail internals, likely useful for bulk file processing or independent analyses.
- The PIMPL design hides threading implementation details from consumers.

Risks:
- `get_completed_tasks() const` returns a non-const reference, which is surprising and could expose internal mutable state unsafely.
- Shared ownership of tasks plus asynchronous completion callbacks can complicate lifetime reasoning.
- Thread-safety guarantees for notifier invocation order, task ordering, and queue reuse are not visible here.

Study notes:
- The API is intentionally small. The first implementation questions to answer are: blocking semantics of `schedule_task`, whether destruction waits, and what happens on task exceptions.
- Completion tracking is explicit, so this is more than a fire-and-forget pool.
