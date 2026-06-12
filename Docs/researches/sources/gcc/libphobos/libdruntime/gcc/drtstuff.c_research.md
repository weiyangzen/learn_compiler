# Research: sources/gcc/libphobos/libdruntime/gcc/drtstuff.c

## Purpose
This file provides fallback `__start_minfo` and `__stop_minfo` section sentinels for ELF targets whose linker does not synthesize those section-boundary symbols automatically.

## Important APIs/data structures
- Conditional exported arrays: `__start_minfo[]` when compiled with `DRT_BEGIN`, and `__stop_minfo[]` when compiled with `DRT_END`.
- Attributes: `used`, `section("minfo")`, and alignment to `sizeof(void *)`.

## Control flow
- No runtime control flow.
- Compile-time control flow selects begin/end sentinel object generation through `-DDRT_BEGIN` or `-DDRT_END`.

## Dependencies
- Active only on `__ELF__` targets.
- Depends on Makefile rules that compile the same file twice into `drtbegin.o` and `drtend.o` when minfo bracketing is unavailable.

## Integration points
- Wired from druntime Makefiles into the runtime and later referenced by linker specs and module-info discovery code.
- Acts as a compatibility layer for targets/linkers lacking native section start/stop symbols.

## Risks
- If linked incorrectly or omitted, runtime module-info scanning can fail because the minfo section boundaries are missing.
- Targets without named section support are intentionally excluded, so portability is limited by object format.

## Test/build signals
- Built only when `DRUNTIME_OS_MINFO_BRACKETING` is false.
- Dual-object compile rules in the Makefiles are the primary build signal for this fallback path.
