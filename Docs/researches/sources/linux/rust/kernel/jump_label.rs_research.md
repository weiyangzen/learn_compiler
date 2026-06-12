# Research: sources/linux/rust/kernel/jump_label.rs

## Purpose
This file exposes Rust support for Linux static keys and jump labels. It provides a safe-looking macro surface for branching on C-defined static keys while keeping the actual use marked unsafe in documentation because the macro must reference a real C static key layout.

## Important APIs/data structures
`static_branch_unlikely!` is the main exported macro. It accepts a static key symbol path, the symbol type, and the field containing the C `static_key`. Under `CONFIG_JUMP_LABEL`, it delegates to `arch_static_branch!`; without jump labels, it falls back to checking `static_key_count`. `arch_static_branch!` emits architecture-provided inline assembly loaded from the generated `generated_arch_static_branch_asm.rs` file. `bool_to_int` is a small const helper used to pass the branch sense into assembly.

## Control flow
The macro first forms raw pointers to the provided key, its field, and the generic `static_key`. If jump labels are disabled, execution directly tests the key count. If enabled, `arch_static_branch!` emits inline assembly with a local label that breaks with `true` on the patched branch target and otherwise returns `false`.

## Dependencies
The implementation depends on `bindings::static_key_false`, `bindings::static_key`, `bindings::static_key_count`, the crate-level `asm!` wrapper from `lib.rs`, `core::mem::offset_of!`, and a generated architecture assembly file in `OBJTREE`.

## Integration points
This module is imported by `kernel::lib` as `pub mod jump_label`, making `kernel::static_branch_unlikely!` available to Rust kernel code that needs feature-flagged fast paths matching C static key behavior.

## Risks
The macro trusts that the caller names a real static key and a correct field. A type or field mismatch can break assembly addressing or read the wrong C storage. Build correctness also relies on the generated assembly include evaluating to a string literal and matching the target architecture ABI.

## Test/build signals
The `const _: &str = include!(...)` assertion checks generated assembly shape at compile time when `CONFIG_JUMP_LABEL` is enabled. Relevant build signals are conditional compilation for `CONFIG_JUMP_LABEL`, availability of `OBJTREE`, and successful inline assembly validation.
