# Research: sources/linux/sound/soc/codecs/cs35l41-lib.c

## Purpose
`cs35l41-lib.c` is the shared support library for CS35L41-family amplifier drivers. It centralizes register-map policy, OTP unpacking, revision errata patches, boost-converter setup, safe-reset and global-enable sequences, GPIO configuration, DSP region description, CSPL mailbox commands, sample-rate errata, and hibernate entry/exit helpers used by the ASoC and related bus-specific drivers.

## Important APIs/Data Structures
- Exported regmap configurations: `cs35l41_regmap_i2c` and `cs35l41_regmap_spi` define 32-bit registers/values, readable/volatile/precious register callbacks, defaults, stride, endian behavior, and cache type.
- OTP tables: `otp_map_1`, `otp_map_2`, and `cs35l41_otp_map_map` describe packed OTP bitfields and their destination registers.
- Errata tables: `cs35l41_reva0_errata_patch`, `cs35l41_revb0_errata_patch`, `cs35l41_revb2_errata_patch`, and `cs35l41_fs_errata_patch`.
- Exported helpers include `cs35l41_test_key_unlock()`, `cs35l41_test_key_lock()`, `cs35l41_otp_unpack()`, `cs35l41_register_errata_patch()`, `cs35l41_set_channels()`, `cs35l41_init_boost()`, `cs35l41_safe_reset()`, `cs35l41_global_enable()`, `cs35l41_mdsync_up()`, `cs35l41_gpio_config()`, `cs35l41_configure_cs_dsp()`, `cs35l41_set_cspl_mbox_cmd()`, `cs35l41_write_fs_errata()`, `cs35l41_enter_hibernate()`, and `cs35l41_exit_hibernate()`.

## Control Flow
Register access is filtered through the readable, volatile, and precious callbacks before regmap caching is applied. Probe-side users unlock the test key, call revision errata registration, unpack OTP into live registers, and lock the test key again. Boost initialization switches on `hw_cfg->bst_type`, applying active/passive shared boost, internal boost coefficient programming, or external boost safe-state sequences. Runtime enable flows through `cs35l41_global_enable()`, which handles internal boost directly, shared boost through MDSYNC setup completed by `cs35l41_mdsync_up()` after PLL lock, and external boost through safe-to-active or active-to-safe register sequences. Hibernate entry first requires safe reset support, configures wake source registers, and writes a mailbox hibernate command without waiting for an ACK; exit retries mailbox wake commands and re-primes wake/power-management registers on failure.

## Dependencies
This file depends on Linux regmap, device logging, polling helpers, bitfield macros, and CS35L41 register definitions from `<sound/cs35l41.h>`. DSP setup depends on `cs_dsp`/wm_adsp memory-region types. It is consumed by the CS35L41 ASoC core and by bus bindings that need the exported regmap configs.

## Integration Points
`cs35l41.c` calls these helpers during probe, DAI setup, DAPM events, interrupt handling, DSP initialization, and runtime power management. `cs35l41-spi.c` uses `cs35l41_regmap_spi`. Other CS35L41-family integrations can reuse exported boost, mailbox, OTP, DSP, and regmap routines.

## Risks
OTP unpacking is bit-offset sensitive; an incorrect OTP map or shift can silently program wrong trim registers. Boost configuration validates inductor, capacitor, and peak-current ranges but still relies on platform firmware/device-tree values matching board hardware. Shared boost enable intentionally splits activation between DAPM and PLL-lock IRQ, which is fragile if IRQ masking or PLL status changes. Hibernate exit has nested retry loops and can leave cache-only callers blocked if wake source or mailbox state is wrong. Test-key register sequences expose protected writes, so ordering failures can affect later register access.

## Test/Build Signals
Build coverage comes from compiling the CS35L41 library and any module importing its GPL symbols. Runtime signals include probe logs for errata/OTP failures, boost DT validation errors, mailbox status errors, and hibernate timeout messages. No KUnit tests are present in this file; practical validation requires regmap-accessible hardware or mocks that cover OTP, boost types, mailbox states, and suspend/resume.
