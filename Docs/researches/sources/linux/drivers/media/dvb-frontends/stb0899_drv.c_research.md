# Research: sources/linux/drivers/media/dvb-frontends/stb0899_drv.c

## Purpose
`stb0899_drv.c` is the main Linux DVB frontend driver for the STB0899 multistandard satellite demodulator. It supplies I2C/S2 register access, initialization, DiSEqC and LNB control, frontend search dispatch, signal/statistics reporting, I2C repeater control, attach/detect logic, and `dvb_frontend_ops` registration.

## Important APIs and Data Structures
- Exported/public helper functions include `stb0899_read_reg()`, `_stb0899_read_s2reg()`, `stb0899_read_regs()`, `stb0899_write_regs()`, `stb0899_write_reg()`, `stb0899_write_s2reg()`, `stb0899_i2c_gate_ctrl()`, and `stb0899_attach()`.
- Static lookup tables convert raw measurements into C/N and RF strength estimates for DVB-S and DVB-S2.
- `stb0899_ops` advertises `SYS_DVBS`, `SYS_DVBS2`, and `SYS_DSS` with custom search, status, SNR, strength, BER, voltage, tone, and DiSEqC operations.
- `struct stb0899_state`, `struct stb0899_config`, and register/field macros are defined in companion headers.

## Control Flow
Attach allocates state, stores config/I2C/verbosity, copies frontend ops, seeds IQ inversion from config, wakes clocks, reads the device/core IDs, and returns the frontend if the chip ID is nonzero.

Initialization writes board-provided device, S2 demod, S1 demod, S2 FEC, and test tables, then performs calculated initialization and DiSEqC setup. `stb0899_init_calc()` reads master clock/rolloff, computes internal `mclk`, seeds S2 AGC and RRC state, and initializes acquisition defaults.

Search (`stb0899_search()`) copies DVB properties into internal params, validates symbol rate, selects delivery mode registers, optionally sets tuner RF gain, chooses low or high master clock, sets tuner bandwidth, then dispatches to `stb0899_dvbs_algo()` or `stb0899_dvbs2_algo()`. It marks `internal->lock` based on algorithm result.

Read callbacks branch by delivery system. DVB-S/DSS status relies on Viterbi and puncture state; DVB-S2 status checks UWP/CSM and packet delineator flags. Signal strength, SNR, and BER use different raw registers and scaling per delivery system. DiSEqC operations manage FIFO precharge, TX/RX idle polling, burst mode, and 22 kHz tone divider setup. Voltage control writes GPIO configuration registers.

## Dependencies
The file depends on Linux I2C, mutex/memory/module support, DVB frontend/SEC/DiSEqC types, STB0899 private and register headers, and the acquisition algorithms in `stb0899_algo.c`. It also depends on board-provided tuner callbacks in `struct stb0899_config`.

## Integration Points
Board drivers call `stb0899_attach()` with register init tables, clock values, post-processing GPIO policy, and tuner callbacks. Tuner access goes through `stb0899_i2c_gate_ctrl()`. DVB core invokes the custom search algorithm and frontend ops. The algorithms call back into this file's register helpers.

## Risks
- Register access has special workarounds for `0xf2xx`/`0xf6xx` pages; missing those follow-up reads can break hardware behavior.
- `stb0899_search()` uses `internal->srate` for RF gain before assigning it in the current search, so gain selection may depend on stale state.
- Many config pointers are assumed valid during `stb0899_init()` table loops.
- Some wakeup support is implemented but not wired in `stb0899_ops`.
- Signal/statistics values depend on lookup tables and only update meaningfully after `internal->lock`.

## Test and Build Signals
Build should link with `stb0899_algo.c` and register macros, exporting `stb0899_attach()`. Runtime smoke tests should confirm clock wakeup, device ID detection, all init table loops reaching sentinels, I2C repeater toggling, tuner callbacks, DVB-S search success/failure, DVB-S2 search success/failure, DiSEqC master/reply/burst paths, tone/voltage GPIO writes, and status/statistics transitions after lock.
