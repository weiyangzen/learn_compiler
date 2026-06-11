# Research: sources/llvm-project/clang/lib/Sema/SemaAVR.cpp

Source group: `group-004964-6f0e39f4ac0e`
Grouped report: `Docs/researches/groups/group-004964-6f0e39f4ac0e_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaAVR.cpp`
Purpose: minimal AVR-specific semantic handling for interrupt-related attributes.

Important symbols/configuration:
- `SemaAVR::handleInterruptAttr` and `handleSignalAttr` are near-parallel handlers for AVR `interrupt` and `signal`.
- Both require the subject to be a function/method, zero arguments, and `void` return type.
- Diagnostics use `warn_interrupt_signal_attribute_invalid` with AVR-specific selector values.

Dependencies:
- Uses generic attribute helpers from `Sema`: `isFuncOrMethodForAttrSubject`, `hasFunctionProto`, `getFunctionOrMethodNumParams`, `getFunctionOrMethodResultType`, and `handleSimpleAttribute`.
- Relies on parsed attribute metadata in `ParsedAttr`.

Integration role:
- Provides target-specific semantic constraints that generic attribute parsing cannot express.
- Keeps AVR interrupt ABI assumptions enforced at declaration time.

Risks:
- Extremely small surface area, but duplicated logic between `interrupt` and `signal` means changes must stay synchronized.
- It warns and returns rather than transforming declarations, so diagnostics quality is the main correctness point.

Study notes:
- This file is a good contrast with `SemaARM.cpp`: same target-specific sema pattern, but limited to declaration attributes instead of builtin calls.
