# Research: sources/linux/tools/objtool/arch/x86/special.c

## Purpose

`special.c` implements x86-specific special-section behavior for alternatives, alternative relocations, switch-table discovery, and CPU feature-name formatting.

## Important APIs and Data Structures

- `arch_handle_alternative()` normalizes `orig_len` for nested `ALTERNATIVE()` groups.
- `arch_support_alt_relocation()` allows relocations in x86 alternatives.
- `arch_find_switch_table()` recognizes x86 jump-table relocations for indirect switch jumps.
- `arch_cpu_feature_name()` maps feature numbers to generated names from `cpu-feature-names.c`.

## Control Flow

Alternative handling tracks the current group and previous alternative. When multiple alternatives share the same original section and offset, it expands each entry's original length to the maximum seen in the group so generic CFI propagation uses a consistent replacement span.

Switch-table lookup searches for a relocation in the indirect jump instruction that references a rodata section. It rejects symbol-associated tables unless the section is the C jump-table section, adjusts PC-relative table offsets by four bytes for `R_X86_64_PC32`, resolves the first table-entry relocation, and marks rare RIP-relative table jumps as a reason to ignore unreachable-code warnings for the object.

## Dependencies

This file depends on generic special-section and ELF helpers, objtool options, x86 CPU feature constants, and the generated `cpu-feature-names.c` table.

## Integration Points

`special_get_alts()` and `check.c` call `arch_handle_alternative()` and `arch_support_alt_relocation()` while building alternative control-flow paths. `check.c` calls `arch_find_switch_table()` while resolving `INSN_JUMP_DYNAMIC` switch statements. `disas.c` calls `arch_cpu_feature_name()` when naming alternative columns.

## Risks

Nested alternative length normalization relies on alternatives arriving in grouped order. Switch-table recognition is intentionally heuristic and can ignore object-wide unreachable warnings for rare RIP-relative patterns. Rejecting symbol-associated rodata except C jump-table sections avoids false positives but can miss unusual compiler output.

## Test and Build Signals

Signals include correct validation of x86 alternatives with nested groups, successful switch validation for compiler jump tables, useful alternative disassembly names using CPU feature names, and no unsupported-relocation errors for valid x86 alternative replacement code.
