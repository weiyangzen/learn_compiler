# Research: sources/linux/drivers/media/dvb-frontends/stb0899_drv.h

## Purpose
`stb0899_drv.h` is the public configuration and attach interface for the STB0899 multistandard frontend driver. It defines initialization table entry formats, board configuration, GPIO post-processing options, IQ inversion policy, and the Kconfig-gated attach API.

## Important APIs and Data Structures
- `struct stb0899_s1_reg` represents a normal 16-bit register address and 8-bit value.
- `struct stb0899_s2_reg` represents an S2 register access using offset, base address, and 32-bit value.
- `enum stb0899_inversion` uses `IQ_SWAP_OFF = +1` and `IQ_SWAP_ON = -1`; algorithms multiply derotator values by this sign.
- GPIO constants define STB0899 GPIO register addresses and pull levels used by post-processing.
- `struct stb0899_postproc` maps events such as power and lock to GPIO/level changes.
- `struct stb0899_config` is the central board contract: init tables, postproc table, inversion, crystal and clock values, transport/FEC/output options, DVB-S2 acquisition constants, and tuner callback hooks.
- `stb0899_attach()` returns a DVB frontend when `CONFIG_DVB_STB0899` is reachable; otherwise an inline stub logs a warning and returns `NULL`.

## Control Flow
Board code fills `struct stb0899_config` and calls `stb0899_attach()`. The implementation stores the config pointer in private state, wakes the device, validates IDs, and later uses the config in `stb0899_init()` to run the init table loops. During search, the config supplies clock choices, DVB-S2 thresholds, LDPC limits, tuner RF gain/frequency/bandwidth callbacks, and post-processing GPIO behavior.

## Dependencies
The header includes Linux kernel/module headers and `<media/dvb_frontend.h>`. It is consumed by `stb0899_drv.c`, `stb0899_algo.c`, `stb0899_priv.h`, board drivers, and optional config-table headers.

## Integration Points
The attach function is the board-driver boundary. The tuner callback fields are the RF integration boundary, while post-processing entries allow lock/power events to drive board GPIOs. Init-table pointers connect board-selected defaults, often from `stb0899_cfg.h`, to the runtime init sequence.

## Risks
- Many `struct stb0899_config` pointer fields are expected to point to sentinel-terminated arrays; invalid or missing arrays can crash init.
- Transport/output fields are declared here but not all are used in the scoped implementation, so board authors must verify actual driver behavior.
- Tuner callbacks are optional, but missing frequency/bandwidth callbacks reduce acquisition reliability.
- The disabled-driver inline makes attach failure nonfatal only if callers check for `NULL`.

## Test and Build Signals
Compile coverage should validate enabled and disabled Kconfig paths. Board integration should verify that init table pointers are non-NULL and sentinel-terminated, clock values match hardware, DVB-S2 constants are populated, postproc arrays have entries for power and lock when used, and tuner callbacks work under the demod I2C repeater.
