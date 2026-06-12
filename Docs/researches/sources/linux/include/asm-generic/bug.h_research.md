# Research: sources/linux/include/asm-generic/bug.h

## Purpose
Provides generic BUG/WARN trap, taint, and unreachable infrastructure used when architectures do not define custom bug handling.

## Important APIs/Data Structures
- Macros and aliases: `CUT_HERE`, `BUGFLAG_WARNING`, `BUGFLAG_ONCE`, `BUGFLAG_DONE`, `BUGFLAG_NO_CUT_HERE`, `BUGFLAG_ARGS`, `BUGFLAG_TAINT(taint)`, `BUG_GET_TAINT(bug)`, `WARN_CONDITION_STR(cond_str)`, `WARN_CONDITION_STR(cond_str)`, `BUG_REL(type, name)`, `BUG_REL(type, name)`, `BUG()`, `BUG_ON(condition)`, `__WARN()`, `WARN_ON(condition)`, `WARN_ON_ONCE(condition)`, `__WARN_printf(taint, arg...)`, and 18 more.
- Data declarations: struct `warn_args`, struct `pt_regs`, struct `pt_regs`, struct `bug_entry`, 2 extern declaration(s).

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation. Configuration branches visible here include `CONFIG_BUG`, `CONFIG_DEBUG_BUGVERBOSE`, `CONFIG_DEBUG_BUGVERBOSE_DETAILED`, `CONFIG_GENERIC_BUG`, `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`, `CONFIG_SMP`. Architecture-provided symbols can short-circuit defaults through guards such as `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`, `HAVE_ARCH_BUG`, `HAVE_ARCH_BUG_ON`, `HAVE_ARCH_WARN_ON`, `WARN`, `WARN_CONDITION_STR`, `WARN_ON`, `WARN_ONCE`. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/compiler.h>`, `<linux/instrumentation.h>`, `<linux/once_lite.h>`, `<linux/panic.h>`, `<linux/printk.h>`.
- Configuration symbols: `CONFIG_BUG`, `CONFIG_DEBUG_BUGVERBOSE`, `CONFIG_DEBUG_BUGVERBOSE_DETAILED`, `CONFIG_GENERIC_BUG`, `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`, `CONFIG_SMP`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_BUG`, `CONFIG_DEBUG_BUGVERBOSE`, `CONFIG_DEBUG_BUGVERBOSE_DETAILED`, `CONFIG_GENERIC_BUG`, `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`, `CONFIG_SMP`.
