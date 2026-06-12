# Research: sources/linux/arch/s390/include/asm/bitops.h

## Purpose
Provides bit manipulation primitives and iteration helpers specialized for s390. It combines arch-specific asm with generic bitops building blocks to satisfy the standard bit API.

## Important APIs/Data Structures
- `union register_pair`: named data layout or tagged type defined here and consumed by other s390 code.
- `generic_test_bit()`: visible helper or internal step that shapes how callers use this file.
- `find_first_bit_inv()`: visible helper or internal step that shapes how callers use this file.
- `set_bit()`: visible helper or internal step that shapes how callers use this file.
- `clear_bit()`: visible helper or internal step that shapes how callers use this file.
- `test_and_clear_bit()`: visible helper or internal step that shapes how callers use this file.
- `__set_bit()`: visible helper or internal step that shapes how callers use this file.
- `_S390_BITOPS_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/typecheck.h>`, `<linux/compiler.h>`, `<linux/types.h>`, `<asm/asm.h>`, `<asm-generic/bitops/atomic.h>`, `<asm-generic/bitops/non-instrumented-non-atomic.h>`, `<asm-generic/bitops/lock.h>`, `<asm-generic/bitops/builtin-ffs.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `generic_test_bit`, `find_first_bit_inv`, `set_bit`, `clear_bit`, `union register_pair`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Inline asm and ordering primitives must preserve exact architecture semantics; subtle changes can break lock-free callers in ways tests rarely isolate.
- These interfaces are consumed widely, so even source-compatible macro changes can alter code generation or memory ordering across the kernel.
- Many helpers are header-only, which shifts most validation to compile/runtime behavior rather than a single linkable unit.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_S390_BITOPS_H`, `arch___set_bit`, `arch___clear_bit`, `arch___change_bit`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
