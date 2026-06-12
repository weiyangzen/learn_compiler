# Research: sources/linux/arch/alpha/kernel/pc873xx.c

## Purpose
This file probes and lightly configures National Semiconductor PC873xx Super I/O chips on Alpha systems. It discovers the configuration port base, identifies the chip model, and exposes helpers to enable EPP 1.9 and IDE interrupt support.

## Important APIs/Data Structures
- Probe state: static `pc873xx_probelist[]`, `pc873xx_names[]`, and global `base`/`model`.
- Query helpers `pc873xx_get_base()` and `pc873xx_get_model()`.
- Register accessors `pc873xx_read()` and `pc873xx_write()`.
- `pc873xx_probe()`: scans possible configuration-port bases and detects the model from `REG_SID`.
- Feature helpers `pc873xx_enable_epp19()` and `pc873xx_enable_ide()`.

## Control Flow
`pc873xx_probe()` iterates candidate base ports (`0x398`, `0x26e`), reserves the I/O region if available, reads the SID register, and classifies the chip by matching high bits against known model encodings. If a candidate is not recognized, the reserved region is released and probing continues. `pc873xx_write()` disables local interrupts, writes register selector plus data twice, then restores interrupts because the device requires duplicate writes. Feature helpers read one control register, modify a small bitfield, and write it back while logging the action.

## Dependencies
- I/O region reservation from `<linux/ioport.h>`.
- Port I/O from `<asm/io.h>`.
- Register numbers and model constants from `"pc873xx.h"`.

## Integration Points
- Provides shared Super I/O detection/configuration helpers to Alpha platform setup code.
- Depends on the generic Alpha I/O implementation for actual port accesses.

## Risks
- Probe success returns `1` or `-1` instead of standard `0`/`-errno`, so callers must know this convention.
- The reserved I/O region for the successful base is intentionally retained; callers must not assume probe cleans up.
- Model detection uses bit-pattern heuristics and does not recognize every nominal constant defined in the header.

## Test/Build Signals
- Build signals: straightforward compile against `pc873xx.h`.
- Runtime signals: info logs when enabling EPP or IDE; probe failures are silent except for the returned status.
- No tests exist; validation is correct chip identification and successful peripheral enablement on hardware.
