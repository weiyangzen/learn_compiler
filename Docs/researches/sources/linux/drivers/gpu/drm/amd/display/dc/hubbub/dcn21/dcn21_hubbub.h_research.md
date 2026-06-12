# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn21/dcn21_hubbub.h

## Purpose
Declares DCN2.1 hubbub register/mask lists for host VM/rIOMMU and VM-row watermarks, plus public APIs for DCHUB init, watermark programming/readback, and construction.

## Important APIs and Data Structures
- `HUBBUB_HVM_REG_LIST()` adds fractional urgent bandwidth, refcycles per memory trip, host VM control, DCHVM control, clock control, and rIOMMU status registers.
- `HUBBUB_REG_LIST_DCN21()` combines DCN2 common registers, self-refresh watermarks, and HVM registers.
- `HUBBUB_MASK_SH_LIST_HVM()` defines field metadata for VM-row watermarks and host VM/rIOMMU control/status.
- Prototypes expose `dcn21_dchvm_init()`, `hubbub21_init_dchub()`, watermark helpers, readback, and constructor.

## Control Flow
No executable control flow is present. The header describes register fields and callback signatures used by the DCN2.1 implementation.

## Dependencies
It includes DCN2 hubbub definitions and relies on shared Display Core watermark, physical address, and context types.

## Integration Points
DCN2.1 resource files use the register/mask macros. The implementation exports these prototypes to the broader hubbub construction and bandwidth paths.

## Risks
Large macro field lists are sensitive to register naming drift. Because DCN2.1 adds VM-row variants of normal watermarks, callers and implementation must keep normal and VM-row programming synchronized.

## Test and Build Signals
Compile-time signals include successful expansion of HVM fields. Runtime validation includes host VM/rIOMMU initialization and watermark readback matching programmed values.
