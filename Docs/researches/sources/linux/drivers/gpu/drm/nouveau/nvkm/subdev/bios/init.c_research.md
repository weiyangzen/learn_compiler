# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bios/init.c

## Purpose
Implements the VBIOS init-table interpreter used for POST-style hardware setup sequences.

## Important APIs/Data Structures
- Key symbols: `init_exec`, `init_exec_set`, `init_exec_inv`, `init_exec_force`, `init_or`, `init_link`, `init_head`, `init_conn`, `init_nvreg`, `init_rd32`, `init_wr32`, `init_mask`, `init_rdport`, `init_wrport`, `init_rdvgai`, `init_wrvgai`.
- Local includes: `<subdev/bios.h>`, `<subdev/bios/bit.h>`, `<subdev/bios/bmp.h>`, `<subdev/bios/conn.h>`, `<subdev/bios/dcb.h>`, `<subdev/bios/dp.h>`, `<subdev/bios/gpio.h>`, `<subdev/bios/init.h>`.
- Data model: functions operate on the shadowed `struct nvkm_bios` image and usually return BIOS offsets or fill caller-provided versioned parser structs.

## Control Flow
The interpreter builds an `nvbios_init` context, dispatches opcodes through `init_opcode[]`, and each opcode helper decodes operands from BIOS bytes to perform MMIO, I/O, GPIO, I2C, AUX, PLL, timing, delay, condition, repeat, and branch operations.

## Dependencies
Uses the BIOS byte accessors from `subdev/bios.h` and versioned public table declarations from its matching `subdev/bios/*.h` header. Most table locators depend on BIT entries via `subdev/bios/bit.h`; DCB-derived files depend on `subdev/bios/dcb.h`.

## Integration Points
Consumed by NVKM display, memory, clock, thermal, power, PMU, and init code that needs structured data from the shadowed VBIOS. The functions return BIOS offsets or fill caller-provided structs, leaving policy decisions to higher-level subdevices.

## Risks
The parser trusts version, header, count, and length fields after local validation. Unsupported table versions return zero or errors, so callers must handle missing data. Offset arithmetic is safe only when routed through `nvbios_rd*()` bounds checks and when table count/length fields are sane.

## Test/Build Signals
Build signal is successful compilation through `subdev/bios/Kbuild`. Runtime signals are successful nouveau probe on boards with matching VBIOS tables, useful `nvkm_warn()` messages for unknown versions, and no out-of-bounds warnings from `nvbios_addr()`.
