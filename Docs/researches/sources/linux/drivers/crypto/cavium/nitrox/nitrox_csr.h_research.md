# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_csr.h

## Purpose
- Defines the Nitrox hardware CSR address map and the bitfield unions used to program and inspect the CNN55XX hardware blocks.

## Important APIs/Data Structures
- The first half of the file is register-offset macros for EMU, UCD, AQM, NPS core/packet, POM, BMI, EFL, BMO, LBC, reset, fuse, and mailbox registers.
- The second half provides unions such as `aqmq_*`, `emu_*`, `nps_pkt_*`, `nps_core_*`, `efl_*`, `bmi_*`, `bmo_ctl2`, `pom_int_ena_w1s`, `lbc_*`, `rst_boot`, and `fus_dat1`.
- Core topology constants like `NR_CLUSTERS`, `AE_MAX_CORES`, `SE_MAX_CORES`, and `ZIP_MAX_CORES` are also centralized here.

## Control Flow
- Header-only and declarative; runtime logic in HAL and ISR files reads/writes these CSRs using the layouts defined here.
- The unions encode how fields are packed on BE/LE builds.

## Dependencies
- Includes `<linux/types.h>` and `<asm/byteorder.h>`.

## Integration Points
- `nitrox_hal.c` uses the CSR offsets and unions to configure every hardware unit.
- `nitrox_isr.c` decodes interrupt and error status using these unions.
- `nitrox_dev.h` and `nitrox_lib.c` derive queue register addresses from the macros here.

## Risks
- This file is a single source of truth for a large hardware surface area; wrong offsets or bit layouts would cascade into configuration, interrupt handling, and hardware-info discovery failures.
- Many unions represent W1S/W1C or mixed status/control semantics, so callers must preserve the exact access pattern described by the hardware.

## Test/Build Signals
- Build signal: successful compilation of HAL/ISR/device code against the field names defined here.
- Runtime signal: queue initialization, interrupt clearing, mailbox delivery, and hardware info detection all depend on this CSR map matching the chip.
