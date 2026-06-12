# Research: sources/linux/drivers/watchdog/hpwdt.c

## Purpose
This file implements the HPE iLO2+ hardware watchdog for supported PCI devices. It supports watchdog-core operation, optional NMI pretimeout decoding, kdump-specific behavior, PCI memory-mapped timer registers, and suspend/resume handling.

## Important APIs/data structures
The static `hpwdt_dev` is the watchdog device. Global MMIO pointers address NMI status, timer reload, and timer control registers. PCI ID tables identify supported and blacklisted devices. `hpwdt_ops` supplies start, stop, ping, set_timeout, get_timeleft, and optionally set_pretimeout.

## Control flow
PCI probe verifies subsystem vendor and blacklist, enables the PCI device, maps BAR1, initializes register pointers, detects already-running hardware, registers NMI handlers when configured, applies watchdog timeout and nowayout, handles crash-kernel policy, sets parent, and registers the watchdog. Start writes reload ticks and control bits including optional pretimeout. Ping rewrites reload ticks. Stop clears enable. Pretimeout configuration toggles a fixed 9-second NMI pretimeout. NMI handlers identify HPE-origin NMIs, optionally stop or extend the watchdog for kdump, and call `nmi_panic`.

## Dependencies
The driver depends on PCI, watchdog core, MMIO, crash dump detection, optional architecture NMI support, and HPE/Compaq PCI IDs.

## Integration points
It binds as PCI driver `hpwdt`. Module parameters include `soft_margin`, alias `timeout`, `nowayout`, `kdumptimeout`, and optional `pretimeout`. `max_hw_heartbeat_ms` lets watchdog core support larger software timeouts than the hardware reload value.

## Risks
The device is represented by global singleton state, so multiple matching PCI devices are not supported independently. NMI handler registration can fail due to exclusivity. Kdump and pretimeout policy alter hardware behavior late in failure paths.

## Test/build signals
Build should cover `CONFIG_HPWDT_NMI_DECODING` on and off. Runtime validation should include blacklist handling, running-hardware handoff, timeout/pretimeout interactions, kdump mode, suspend/resume, and NMI handler registration unwind.
