# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_riscv_pri.h

## Purpose
Defines the GH100 RISC-V CPU control register and the halted-state field values.

## Important APIs/Data Structures
- Macro/register families: `NV_PRISCV_RISCV_CPUCTL`.
- Defines 4 non-guard macro entries in this header.

## Control Flow
Firmware-control code reads `NV_PRISCV_RISCV_CPUCTL` and tests `HALTED` to decide whether the embedded RISC-V core is stopped or running during reset/boot sequencing.

## Dependencies
- No direct includes.
- Intended to be included beside Nouveau register/push helpers such as `nvhw/drf.h` or class-specific push-buffer code that understands `lo:hi` field macros.

## Integration Points
- Integrated with GPU-family-specific initialization, firmware, memory-management, or engine code that targets `gh100` registers.
- Register/field families present: `NV_PRISCV_RISCV_CPUCTL`.
- Consumers typically combine these definitions with `nvhw/drf.h` and `nvkm_rd32`/`nvkm_wr32` accessors.

## Risks
A wrong halted interpretation can race firmware loading, reset, or boot-release logic.

## Test/Build Signals
- Build signal: protected by an include guard.
- no standalone tests in the header; validation comes from successful Nouveau builds and hardware paths that exercise the generated register/class constants.
