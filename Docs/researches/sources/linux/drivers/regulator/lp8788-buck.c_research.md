# Research: sources/linux/drivers/regulator/lp8788-buck.c

## Purpose
This platform driver registers the buck regulators of the TI LP8788 MFD. It supports four bucks, with special DVS voltage-register selection for BUCK1 and BUCK2 and simpler regmap-backed voltage selection for BUCK3 and BUCK4.

## Important APIs/Data Structures
`struct lp8788_buck` stores the parent `struct lp8788`, registered regulator, DVS data, and DVS GPIOs. `lp8788_buck_desc[]` describes four buck regulators with shared linear ranges from 500 mV and 800 mV upward. Local helpers choose DVS mode, select the active VOUT register, set GPIO-controlled DVS pins, compute enable time, and control forced PWM mode.

## Control Flow
Probe validates `pdev->id`, allocates buck state, initializes DVS mode for BUCK1/2, then registers the descriptor with parent regmap and optional platform init data. BUCK1/2 set/get voltage first select the active VOUT register according to DVS pin/register state, while BUCK3/4 use standard descriptor vsel fields.

## Dependencies
The driver depends on the LP8788 MFD parent, its regmap and platform data, GPIO descriptor APIs, regulator core helpers, and platform device name `LP8788_DEV_BUCK`.

## Integration Points
Parent platform data may provide `buck1_dvs`, `buck2_dvs`, and per-buck init data. DVS GPIO names are `"dvs"` with indexed pins for BUCK2. Consumers use standard voltage and mode APIs.

## Risks
`lp8788_get_buck_dvs_ctrl_mode()` ignores read failures and may default based on stale stack data. Failed DVS GPIO requests fall back to register-based DVS mode instead of failing probe. BUCK1/2 address selection relies on GPIO state matching hardware pin control.

## Test/Build Signals
Build requires LP8788 MFD headers. Runtime validation should exercise BUCK1/2 DVS register and external-pin modes, BUCK3/4 standard vsel paths, enable-time decoding, PWM mode toggles, invalid platform IDs, and fallback behavior when DVS GPIOs are absent.
