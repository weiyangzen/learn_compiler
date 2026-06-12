# Research: sources/linux/drivers/watchdog/arm_smc_wdt.c

## Purpose
This driver controls a watchdog implemented by ARM EL3 firmware through Secure Monitor Calls. It converts watchdog-core operations into a small SMC command protocol.

## Important APIs/Data Structures
`enum smcwd_call` defines firmware calls for init, timeout setting, enable, pet, and get-timeleft. `smcwd_call()` is the central wrapper around `arm_smccc_smc()`, mapping PSCI-style return codes to Linux errors. Watchdog operations are `smcwd_start()`, `smcwd_stop()`, `smcwd_ping()`, `smcwd_set_timeout()`, and optional `smcwd_get_timeleft()`.

## Control Flow
Probe allocates a watchdog device, reads optional `arm,smc-id` or defaults to `0x82003D06`, stores it as driver data, and calls firmware `SMCWD_INIT`. It selects ops with or without `.get_timeleft` depending on firmware support, initializes min/max/current timeout from SMC return registers, applies module parameters, programs the timeout, and registers the watchdog. Start and stop call `SMCWD_ENABLE` with 1 or 0; ping calls `SMCWD_PET`.

## Dependencies
The file depends on ARM SMCCC support, PSCI return-code definitions, devicetree match `"arm,smc-wdt"`, platform devices, module parameters, and watchdog core APIs.

## Integration Points
It is selected by `ARM_SMC_WATCHDOG` and built as `arm_smc_wdt.o`. Firmware provides the real hardware policy; Linux integrates through watchdog core and devicetree supplies the SMC function id when nondefault.

## Risks
The driver trusts firmware-provided timeout bounds and semantics. Unsupported optional get-timeleft is handled, but unexpected firmware return codes become `-EIO`. The SMC function id is stored by pointer casting, so only integer ids fitting the casted path are expected.

## Test/Build Signals
Build signals require ARM/ARM64, OF, and `HAVE_ARM_SMCCC`. Runtime signals include successful `SMCWD_INIT`, min/max timeout reporting from firmware, optional get-timeleft support selection, `watchdog_init_timeout()` honoring module `timeout`, and stop-on-reboot/unregister calls reaching firmware.
