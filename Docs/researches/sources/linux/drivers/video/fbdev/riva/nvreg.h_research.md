# Research: sources/linux/drivers/video/fbdev/riva/nvreg.h

## Purpose
`nvreg.h` provides legacy NVIDIA register-manipulation macros for bitfields, device-register access, VGA sequencer/CRTC access, and chip-type declarations. In this driver subset, its most visible role is supporting VGA timing bitfield construction in `fbdev.c`.

## Important APIs/Data Structures
Important macros include `BITMASK`, `MASKEXPAND`, `SetBF`, `GetBF`, and `MaskAndSetBF` for compact bitfield expressions such as `6:6` and `4:0`. The `DEVICE_*` macro family builds device-specific read/write helpers such as `PFB_Read`, `PFIFO_Write`, and `PRAMDAC_Val` around an external `nvCONTROL` pointer. The header also defines raw port-I/O helpers `CRTC_Write`, `CRTC_Read`, `SR_Write`, and `SR_Read`, plus `NVChipType`.

## Control Flow
There is no independent runtime control flow. `fbdev.c` uses `SetBF` and `GetBF` indirectly through local macros like `SetBitField()` while assembling VGA CRTC overflow bits in `riva_load_video_mode()`. The port-I/O and `DEVICE_*` families are legacy interfaces not central to the current MMIO-heavy code path.

## Dependencies
The `DEVICE_*` macros assume register-offset macros named like `NV_<device>_<reg>` and a global `volatile unsigned *nvCONTROL`, neither of which are defined in this listed subset. The port-I/O macros assume `outb()`/`inb()` availability through architecture I/O headers. `fbdev.c` can use the bitfield macros without those global register definitions.

## Integration Points
`nvreg.h` is included by `fbdev.c` and `nv_driver.c`. In practice, `fbdev.c` relies on the bitfield helpers to translate calculated mode timings into VGA register fields, while `nv_driver.c` primarily uses it for shared legacy context. The header also documents the older register naming model behind the hardware tables and RIVA programming code.

## Risks
Several macros are unsafe in modern C terms: they evaluate arguments directly, rely on unusual ternary expressions embedded in macro parameters, and are not type-safe. `PTIMER_Val` contains a spelling typo (`PTIEMR`) that would break use of that macro. The duplicated `PMC_*` macro block is harmless but signals legacy maintenance risk. The `DEVICE_*` macros can only work in translation units that provide the expected global register namespace.

## Test/Build Signals
Build signal is successful preprocessing of files that include `nvreg.h`, especially `fbdev.c` timing expressions using `SetBF`/`GetBF`. Runtime signal is correct mode timing, because malformed bitfield expansion would surface as broken CRTC programming. There are no standalone tests for this header.
