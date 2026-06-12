# Research: sources/linux/rust/kernel/bug.rs

## Purpose

This file provides Rust macro support for Linux `WARN` functionality across architecture and configuration variants. It exports `warn_flags!`, `warn_on!`, and a helper to encode taint flags.

## Important APIs/data structures

- Multiple `warn_flags!` macro definitions are selected by `CONFIG_BUG`, architecture, and verbose debug configuration.
- `bugflag_taint(value: u32) -> u32` shifts taint bits into BUG flag encoding.
- `warn_on!(cond)` evaluates a condition once, emits a warning if true, and returns the condition value.

## Control flow

`warn_on!` stores the condition result, chooses a condition/file string depending on `CONFIG_DEBUG_BUGVERBOSE_DETAILED`, and calls `warn_flags!` with `BUGFLAG_WARNING | bugflag_taint(TAINT_WARN)` when the condition is true. On most non-UML, non-excluded architectures with `CONFIG_BUG`, `warn_flags!` emits inline assembly metadata into architecture-generated warning/reachable sections. UML calls `warn_slowpath_fmt`; LoongArch/ARM call `WARN_ON(true)`; no-BUG builds expand to nothing.

## Dependencies

The macros depend on generated C bindings for BUG flags, taint constants, `bug_entry`, `WARN_ON`, and `warn_slowpath_fmt`; on `asm!`; and on generated architecture assembly snippets under `OBJTREE`.

## Integration points

Kernel Rust code can use `warn_on!` as a Rust equivalent of C `WARN_ON`, preserving condition return semantics. The macro exports at crate root and uses `$crate` paths so it can be invoked from other modules.

## Risks

The inline assembly path is configuration- and architecture-sensitive and relies on generated files existing in `OBJTREE`. The no-BUG expansion of `warn_flags!` discards warning side effects, but `warn_on!` still evaluates and returns the condition. File/condition string handling must remain compile-time safe for assembly metadata.

## Test/build signals

No local tests are defined. Build coverage is primarily configuration matrix compilation across BUG, UML, verbose, and architecture branches.
