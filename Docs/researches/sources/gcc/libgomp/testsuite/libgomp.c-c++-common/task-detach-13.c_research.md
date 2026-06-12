# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/task-detach-13.c

**Purpose**
Runtime test for detached task semantics, event fulfillment ordering, and task completion behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `fulfill_thread`, `main`.
- File-scope or top-level state: `int finished = 0;`; `int event_pending = 0;`; `omp_event_handle_t detach_event;`.
- OpenMP constructs under test: `parallel`, `single`, `task`.
- Important APIs/builtins: `omp_event_handle_t`, `omp_fulfill_event`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `fulfill_thread` set up reusable OpenMP regions or checks.
- The core behavior is driven by task creation and synchronization, so correctness depends on runtime ordering and completion semantics rather than sequential control flow.

**Dependencies**
- Headers: `omp.h`, `unistd.h`, `pthread.h`, `stdio.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.

**Integration Points**
- Integrated with the DejaGnu testsuite as a runtime test case.
- Exercises runtime scheduling and synchronization paths inside libgomp rather than only compiler front-end parsing.

**Risks**
- Task-order assumptions are easy to break when runtime scheduling changes, especially in detach or reduction cases with nested tasks.

**Test/Build Signals**
- Harness directives: `/* { dg-do run { target *-*-linux* *-*-gnu* *-*-freebsd* } } */`; `/* { dg-timeout 10 } */`.
