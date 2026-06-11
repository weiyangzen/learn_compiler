# Research: sources/llvm-project/clang/lib/Headers/riscv_corev_alu.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/riscv_corev_alu.h`
Purpose: exposes CORE-V ALU extension intrinsics (`xcvalu`) for scalar arithmetic helpers.

Important symbols/configuration:
- Defines `__riscv_intrinsic_xcvalu`.
- Active under `__riscv_xcvalu`.
- `__DEFAULT_FN_ATTRS` is `always_inline,nodebug`.
- Functions include absolute value, signed/unsigned set-less-equal, min/max, sign/zero extension helpers, clip/clipu, and scaled add/sub variants (`addN`, `addRN`, `subN`, `subRN` and unsigned forms).

Dependencies:
- Uses both RISC-V-specific builtins and generic builtins like `__builtin_abs`, `__builtin_elementwise_min`, `__builtin_elementwise_max`.

Integration role:
- Thin convenience layer over builtins for vendor/extension-specific scalar ALU instructions.

Risks:
- Uses C `long`/`unsigned long`, so ABI width tracks target data model, not an explicit fixed-width integer type.
- Shift/count parameters use `uint8_t`; valid ranges and hardware truncation semantics are not documented here.

Study notes:
- This header mixes custom ISA builtins with generic compiler elementwise helpers.
- The `N`/`RN` suffix families appear to encode shifted or rounded scaled arithmetic; precise semantics come from the builtin/instruction definitions, not the wrapper body.
