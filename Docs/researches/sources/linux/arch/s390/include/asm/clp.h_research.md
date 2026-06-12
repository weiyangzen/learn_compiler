# Research: sources/linux/arch/s390/include/asm/clp.h

## Purpose
Defines CLP request and response layouts and return codes for service-style processor/platform queries. The header is mostly binary protocol description rather than executable logic.

## Important APIs/Data Structures
- `struct clp_req_hdr`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct clp_rsp_hdr`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct clp_req_slpc`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct clp_rsp_slpc`: named data layout or tagged type defined here and consumed by other s390 code.
- `_ASM_S390_CLP_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `CLP_BLK_SIZE`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `CLP_SLPC`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `CLP_LPS_BASE`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- No direct includes; the file is largely self-contained and intended to be included from already-prepared compilation units.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `struct clp_req_hdr`, `struct clp_rsp_hdr`, `struct clp_req_slpc`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- The file describes binary layouts or trap conventions that must stay aligned with hardware, firmware, or toolchain expectations.
- Consumers often assume field sizes and bit positions exactly, so structure packing or macro drift is high risk.
- Because the interface is architecture-specific, regressions are usually caught only on s390 hardware or emulation.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_CLP_H`, `CLP_BLK_SIZE`, `CLP_SLPC`, `CLP_LPS_BASE`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
