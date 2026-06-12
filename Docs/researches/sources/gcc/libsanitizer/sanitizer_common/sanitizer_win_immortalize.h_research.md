# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_win_immortalize.h

## Purpose
Defines thread-safe, pre-CRT-safe helpers for constructing process-global objects on Windows whose destructors are intentionally never run.

## Important APIs/Data Structures
- Minimal fallback declarations for `INIT_ONCE`, `PINIT_ONCE`, `InitOnceExecuteOnce`.
- Templates `immortalize_impl<Ty>`, `immortalize_impl<Ty, Arg>`.
- User-facing helpers `immortalize<Ty>()` and `immortalize<Ty, Arg>(Arg)`.

## Control Flow
Each `immortalize` instantiation owns a static `INIT_ONCE` flag plus aligned storage. The first caller triggers `InitOnceExecuteOnce`, which placement-news the object into static storage; later callers return the same object reference. No destructor path exists by design.

## Dependencies
Requires Windows support, placement new support from `sanitizer_placement_new.h`, and the weak/link definitions header. It also carries local fallback type declarations to satisfy XFG/call-signature requirements when full Windows headers are unavailable.

## Integration Points
Used for sanitizer global singletons that must be safe before normal CRT initialization or must survive until process termination without teardown ordering issues, such as callback maps in Windows interception code.

## Risks
Leaking process-lifetime objects is deliberate, but it means resources are never reclaimed and constructors must be safe for one-time static initialization. Passing arguments by address through `InitOnceExecuteOnce` requires the construction callback to consume them synchronously.

## Test/Build Signals
Header-only behavior is validated indirectly through components that depend on singleton initialization during early startup. Correct Windows compilation and reliable first-use initialization under concurrency are the meaningful signals.
