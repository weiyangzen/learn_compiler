# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-names-gnu-push-tls-address.s

## Purpose

This test verifies that BOLT can rebuild `.debug_names` when a global thread-local variable has a `DW_AT_location` expression containing `DW_OP_GNU_push_tls_address`. The source model is `thread_local int x = 0;` with `main` assigning to and returning `x`.

## Important APIs and Data Structures

- The lit commands use `llvm-mc`, `%clang`, `llvm-bolt --update-debug-sections`, `llvm-dwarfdump --debug-names --debug-info`, and FileCheck.
- The key DIE is a `DW_TAG_variable` named `x` with type `int`, external linkage, declaration location, and a TLS location expression.
- The object contains a `.tbss` TLS symbol `x`, a weak TLS wrapper `_ZTW1x`, and DWARF sections for abbreviations, compile-unit info, strings, addresses, and the preexisting `.debug_names`.
- The post-BOLT name entry for `x` must use `DW_IDX_die_offset` pointing back to the variable DIE.

## Control Flow

The assembly creates a minimal executable with TLS data and DWARF metadata. BOLT rewrites debug sections and regenerates the name index. The check first captures the DIE offset of the variable `x` in `.debug_info`, then verifies that the `.debug_names` entry for string `x` references that same DIE offset and leaves the parent unindexed.

## Dependencies

- Depends on GNU TLS relocation/expression semantics: the variable location uses a constant offset plus `DW_OP_GNU_push_tls_address`.
- Requires ELF TLS support, x86_64 relocation handling, and DWARF v5 string/address tables.
- Uses BOLT's debug-info reader and name-index writer, plus `llvm-dwarfdump`'s ability to print the GNU DWARF operation.

## Integration Points

This test connects BOLT debug rewriting with target/ABI-specific TLS metadata. It ensures a TLS location expression does not prevent the variable DIE from being retained, remapped, and indexed in `.debug_names`.

## Risks

- TLS expressions can be mishandled as ordinary absolute addresses, especially when rewriting locations.
- If BOLT drops or misparses vendor DWARF operations, the variable may lose its index entry.
- The test checks a single variable, so broader TLS expression variants would need separate coverage.

## Test and Build Signals

The pass signal is a successful `BOLT` FileCheck match showing the `DW_TAG_variable` for `x` with `DW_OP_const8u 0x0, DW_OP_GNU_push_tls_address`, followed by a `.debug_names` hash/name entry for `x` whose `DW_IDX_die_offset` matches the captured DIE offset.
