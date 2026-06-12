# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_device.h

## Purpose
This header declares the CN23XX PF-specific LiquidIO state, exported setup entry point, PF timing helper, SR-IOV configuration hook, firmware-loaded check, and VF mailbox management APIs.

## Important APIs/Data Structures
- `struct octeon_cn23xx_pf` contains PF interrupt summary/enable register pointers, the PF interrupt mask, and the active `octeon_config`.
- `struct oct_vf_stats` is the PF-visible aggregate VF statistics structure with packet, byte, broadcast, and multicast counters.
- `setup_cn23xx_octeon_pf_device()` installs CN23XX PF operations into an `octeon_device`.
- `cn23xx_sriov_config()`, `cn23xx_fw_loaded()`, `cn23xx_tell_vf_its_macaddr_changed()`, and `cn23xx_get_vf_stats()` provide PF-side SR-IOV support.

## Control Flow
- The header itself has no runtime control flow.
- At runtime, PF setup code allocates or casts `oct->chip` as `struct octeon_cn23xx_pf`, fills the config pointer and interrupt registers, and exposes the declared helpers to the rest of LiquidIO.

## Dependencies
- Includes `cn23xx_pf_regs.h` for hardware register definitions.
- Depends on LiquidIO core declarations of `struct octeon_device` and `struct octeon_config` from including translation units.

## Integration Points
- `cn23xx_pf_device.c` implements all declarations and exports several of them for other LiquidIO objects.
- PF main, VF representor, or management paths can call the VF notification and stats helpers without directly knowing mailbox register details.

## Risks
- `struct oct_vf_stats` must fit the mailbox data path used by `cn23xx_get_vf_stats()`; the implementation explicitly rejects oversized structures.
- The header exposes PF-only helpers; callers must not use them for CN23XX VF devices or older CN6XXX devices.

## Test/Build Signals
- Header consumers should compile when `liquidio-core.o` includes `cn23xx_pf_device.c`.
- Link coverage should confirm all declared PF helpers resolve in PF-enabled LiquidIO builds.
