# Research: sources/libabigail/src/abg-workers.cc

Source group: `group-004740-73757cab160a`
Grouped report: `Docs/researches/groups/group-004740-73757cab160a_research.md`

## `sources/libabigail/src/abg-workers.cc`
Purpose: implements a pthread-based worker-thread pool and task queue in `abigail::workers`.

Important symbols/configuration: `get_number_of_threads`, internal `worker`, `queue::priv`, `schedule_task`, `schedule_tasks`, `do_bring_workers_down`, `wait_for_workers_to_complete`, `get_completed_tasks`, and `worker::wait_to_execute_a_task`. The queue owns `tasks_todo`, `tasks_done`, worker threads, notifier callback, and shutdown state `bring_workers_down`.

Dependencies: uses POSIX threads/conds/mutexes directly, STL queue/vector, and forward declarations from `abg-workers.h` for `task_sptr` and notifier types.

Integration role: provides parallel execution infrastructure for libabigail workloads that can be decomposed into `task::perform()` units. Completion notification is serialized under `tasks_done_mutex`, giving ordered callback execution relative to other notifications.

Risks: thread-safety is mixed. `queue::get_size()` reads `tasks_todo.size()` without locking, and `get_completed_tasks()` returns a mutable reference to internal state with no synchronization guarantees. Shutdown sequencing waits for `tasks_todo` to empty, not for all currently running tasks to finish, then relies on joins after broadcasting; that appears intentional but is subtle. `bring_workers_down` is non-atomic and manually guarded, so correctness depends on the existing lock discipline.

Study notes: the core loop is simple: wait on `tasks_todo_cond`, pop FIFO work, `perform()`, append to `tasks_done`, notify, optionally exit if shutdown requested. The main thing to verify when using it is caller-side synchronization around queue inspection and task object lifetime.
