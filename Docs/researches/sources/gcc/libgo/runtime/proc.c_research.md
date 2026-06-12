# Research: sources/gcc/libgo/runtime/proc.c

## Purpose
This file is the main C substrate for libgo scheduling and context management. It owns thread-local `g`, creates OS threads, saves/restores execution contexts, supports stack scanning/traceback switching, sets up goroutine contexts, and records syscall-entry state needed by the Go scheduler and GC.

## Important APIs/data structures
- TLS state: `__thread G *g` exported as `runtime.g`; accessors `runtime_g`, `runtime_m`, `runtime_setg`.
- Thread startup: `runtime_newosproc`, `runtime_mstart`.
- Context switching: `runtime_gogo`, `runtime_mcall`, `setGContext`, `makeGContext`.
- Traceback/GC helpers: `getTraceback`, `gtraceback`, `doscanstackswitch`, `gscanstack`.
- Syscall transitions: `runtime_entersyscall`, `runtime_entersyscallblock` and their noinline helpers.
- Stack allocation lifecycle: `runtime_malg`, `stackfree`, `resetNewG`.
- Context alignment helper `ucontext_arg` and target-specific `fixcontext`/`initcontext` around TLS-sensitive `setcontext`.

## Control flow
`runtime_newosproc` creates detached pthread workers with signals blocked during creation. `runtime_mstart` is the new-thread entrypoint: it binds `g0` to the new `M`, calls `minit`, snapshots the initial stack/context, and then either services restored `mcall`/traceback state or falls into `mstart1`.

`runtime_mcall` saves the current goroutine context and stack state, switches to `m->g0`, and arranges to execute a scheduler function (`FuncVal`) there. `runtime_gogo` performs the inverse longjmp-like switch into another goroutine context. `setGContext` and `makeGContext` initialize saved contexts for goroutines that will later run via `kickoff`.

For diagnostics/GC, `getTraceback` temporarily borrows `gp->m`, switches into the target goroutine, `gtraceback` captures callers into a `Traceback` buffer, and then switches back. `doscanstackswitch` and `gscanstack` do the same pattern for stack scanning.

`runtime_entersyscall`/`runtime_entersyscallblock` preserve registers and stack-position metadata before calling Go-side `reentersyscall*`, allowing the scheduler and GC to treat the goroutine as blocked and scan it safely. `runtime_malg` allocates goroutine stacks either through split-stack support, `runtime_sysAlloc`, or GC-managed memory, while `stackfree` and `resetNewG` recycle that state.

## Dependencies
- `runtime.h`, `arch.h`, `defs.h`, `config.h`.
- `pthread`, `signal`, `ucontext`, and optionally `dl_iterate_phdr`.
- Split-stack helper APIs when `USING_SPLIT_STACK` is enabled.
- Go-side scheduler symbols such as `kickoff`, `mstart1`, `reentersyscall`, `allocg`, and `getMemstats`.

## Integration points
- Core glue layer between libc threading/context APIs and the Go scheduler written in Go.
- Feeds GC and traceback code via saved stack/context metadata.
- Works with `runtime.h` conventions for `G`, `M`, `P`, signal stacks, secondary stacks, and per-thread TLS.

## Risks
- `getcontext`/`setcontext` handling is notoriously platform-fragile; this file already carries Solaris, NetBSD, SPARC, and AIX TLS repair workarounds.
- Context switching and syscall-entry code must remain no-split-stack in critical places or GC metadata becomes invalid.
- Stack bookkeeping differs substantially between split-stack and contiguous-stack builds, increasing configuration-specific risk.
- Reassigning `gp->m` transiently for traceback/scan operations is subtle and easy to break if surrounding invariants change.

## Test/build signals
- Major build shape is controlled by `USING_SPLIT_STACK`, `SETCONTEXT_CLOBBERS_TLS`, architecture, and OS macros.
- The file exports many `runtime.*` symbols, indicating it is a primary ABI surface between C runtime and Go runtime code.
- Correctness is covered indirectly by scheduler startup, goroutine switching, syscall blocking, traceback collection, and GC stack scan behavior; failures usually appear as crashes or deadlocks rather than isolated test failures.
