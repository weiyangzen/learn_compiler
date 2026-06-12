# Research: sources/linux/drivers/watchdog/kempld_wdt.c

## Purpose
Kontron KEM PLD watchdog driver. It supports one or two watchdog stages, optional NMI pretimeout, dynamic stage-width probing, and suspend/resume preservation.

## Important APIs/data structures
- `struct kempld_wdt_data` holds PLD parent data, watchdog_device, stage descriptors, pretimeout, and saved PM status.
- `struct kempld_wdt_stage` describes PLD stage ID and writable timeout mask.
- Stage configuration uses PLD helper APIs `kempld_read*`, `kempld_write*`, and parent mutex helpers.
- `kempld_wdt_ops` implements start, stop, ping, set_timeout, and a custom ioctl for pretimeout get/set.

## Control flow
Probe reads watchdog config, forces nowayout if PLD lock bits are set, probes stage timeout register widths byte-by-byte, assigns timeout and optional pretimeout stages, programs initial timeout/pretimeout, reads existing hardware settings if already enabled, and registers the watchdog. Start configures timeout stage as reset and enables the global watchdog bit. Stop clears enable and verifies it. Ping writes `'K'` to the kick register. Pretimeout configures a stage as NMI and makes the reset stage represent the remaining time. Suspend saves status, updates timeouts, and stops active hardware; resume restores active or inactive state.

## Dependencies
Depends on the KEMPLD MFD parent and its mutex/register helpers, watchdog core, platform driver callbacks, module parameters, and optional NMI feature bit.

## Integration points
Binds as child platform driver `kempld-wdt` beneath a KEMPLD parent device. Integrates with watchdog core and reboot/unregister stop helpers; pretimeout support is exposed through watchdog ioctls.

## Risks
Stage probing writes test values to hardware registers and must restore correctly. Pretimeout arithmetic changes which stage holds which duration. PLD lock bits force nowayout regardless of module parameter. Custom ioctl path must stay consistent with watchdog core pretimeout semantics.

## Test/build signals
Build requires KEMPLD parent support. Runtime signals include successful stage mask discovery, lock-bit warning/nowayout forcing, timeout and pretimeout programming, kick behavior, and suspend/resume restoration.
