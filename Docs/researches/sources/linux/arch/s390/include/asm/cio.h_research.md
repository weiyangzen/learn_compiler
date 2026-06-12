# Research: sources/linux/arch/s390/include/asm/cio.h

## Purpose
Defines the common s390 channel-I/O structures, constants, and DMA helpers used across the I/O stack. It is a large architectural contract for subchannels, IRBs, CCWs, and CHSC support.

## Important APIs/Data Structures
- `struct ccw1`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct ccw0`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct erw`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct erw_eadm`: named data layout or tagged type defined here and consumed by other s390 code.
- `css_schedule_reprobe()`: visible helper or internal step that shapes how callers use this file.
- `cio_dma_free()`: visible helper or internal step that shapes how callers use this file.
- `cio_gp_dma_free()`: visible helper or internal step that shapes how callers use this file.
- `cio_gp_dma_destroy()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/bitops.h>`, `<linux/genalloc.h>`, `<asm/dma-types.h>`, `<asm/types.h>`, `<asm/tpi.h>`, `<asm/scsw.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `css_schedule_reprobe`, `cio_dma_free`, `cio_gp_dma_free`, `cio_gp_dma_destroy`, `struct ccw1`, `struct ccw0`, `struct erw`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Most structures mirror hardware formats, so endianness, packing, and reserved bits must remain stable.
- The header coordinates multiple subsystems and drivers, increasing the blast radius of API changes.
- Many entry points depend on privileged instructions or platform state that generic test environments do not exercise.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_CIO_H_`, `LPM_ANYPATH`, `__MAX_CSSID`, `__MAX_SUBCHANNEL`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
