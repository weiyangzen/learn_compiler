# Research: sources/llvm-project/lldb/source/Utility/ARM_DWARF_Registers.h

## Purpose
`ARM_DWARF_Registers.h` defines ARM DWARF register-number constants for general-purpose, status, floating-point, Wireless MMX, banked mode-specific, VFP/Neon, and quadword registers.

## Important APIs and data structures
- The enum uses `dwarf_`-prefixed constants in the global namespace.
- Core registers include `dwarf_r0` through `dwarf_r12`, `dwarf_sp`, `dwarf_lr`, `dwarf_pc`, and `dwarf_cpsr`.
- Floating-point and SIMD groups include `dwarf_s0` through `dwarf_s31`, `dwarf_f0` through `dwarf_f7`, `dwarf_d0` through `dwarf_d31`, and `dwarf_q0` through `dwarf_q15`.
- Wireless MMX and XScale accumulator constants intentionally overlap at numbers 104 through 111.
- Banked status and register variants cover SPSR and mode-specific R8-R14 values.

## Control flow
This header has no runtime control flow; it is a guarded enum definition for compile-time register numbering.

## Dependencies
The header includes `lldb/lldb-private.h` and uses include guards. It does not define a namespace, so the `dwarf_` prefix is the collision-avoidance mechanism.

## Integration points
ARM register contexts, DWARF unwind readers, debug-info evaluators, and expression support use these constants to interpret ARM register numbers. The overlapping Wireless MMX/XScale definitions document architectural aliasing expected by consumers.

## Risks
Global enum names can collide if other headers define the same `dwarf_*` symbols. Numbering mistakes would affect unwind and debug-register recovery. Overlapping register ranges are intentional but require consumers to understand architecture/profile context before interpreting them.

## Test/build signals
Tests should validate core ARM DWARF mappings, VFP/Neon register mappings, banked register values, and intentional Wireless MMX/XScale overlaps. Build coverage should include ARM register-context and DWARF unwind users.
