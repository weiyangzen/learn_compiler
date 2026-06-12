# Research: sources/linux/drivers/net/wireless/ath/ath12k/ahb.h

## Purpose
`ahb.h` declares the ath12k AHB bus-private state, firmware/remoteproc constants, SMP2P/user-PD signaling IDs, family-driver callback interface, and exported AHB driver registration APIs.

## Important APIs/Data Structures
- Constants define recovery, root/user protection-domain timeouts, SMP2P bit fields, firmware name fragments, user-PD ID masks, and user-PD firmware-name length.
- `enum ath12k_ahb_smp2p_msg_id` defines power-save enter/exit messages.
- `enum ath12k_ahb_userpd_irq` indexes spawn, ready, and stop-ack user-PD IRQs.
- `struct ath12k_ahb_device_family_ops` requires family-specific `probe`, `arch_init`, and `arch_deinit` callbacks.
- `struct ath12k_ahb` stores the AHB-private state embedded behind `ab->drv_priv`: remoteproc, XO clock, root/user-PD completions, SSR notifier, SMEM states, user-PD IRQs/bits, family ops, AHB ops, and SCM-auth state.
- `struct ath12k_ahb_driver` wraps a family name, OF match table, callbacks, and the platform driver object.
- `ath12k_ab_to_ahb()` casts `ath12k_base` private storage to AHB state.

## Control Flow
The header itself has no runtime control flow. It shapes the control flow implemented by `ahb.c`: a family module registers an `ath12k_ahb_driver`, generic AHB probe allocates `struct ath12k_ahb` as driver-private state, then invokes family hooks during probe and remove.

## Dependencies
The header includes Linux clock, Qualcomm remoteproc, platform-device support, and ath12k `core.h`. It depends on `enum ath12k_device_family`, `struct ath12k_base`, `struct ath12k_ahb_ops`, remoteproc types, SMEM state types, completions, and notifier blocks.

## Integration Points
- `ahb.c` is the direct implementation consumer.
- Family-specific AHB modules use `ath12k_ahb_register_driver()` and `ath12k_ahb_unregister_driver()`.
- Core ath12k uses `ath12k_ab_to_ahb()` to reach bus-private state after allocation.
- Remoteproc, SMEM, and platform IRQ code use the constants and fields declared here during power sequencing.

## Risks
- The private-state cast assumes `ath12k_core_alloc()` allocated enough `drv_priv` storage for `struct ath12k_ahb`; mismatches would be catastrophic.
- Timeout constants encode platform expectations and can produce false failures on slow firmware boot/stop paths.
- Firmware name and user-PD constants are platform ABI and must stay aligned with device-tree/firmware packaging.
- Family ops are mandatory; registration rejects missing callbacks, so new family drivers must implement the full callback set even when some hooks are minimal.

## Test/Build Signals
- Compile signal is `CONFIG_ATH12K_AHB` with all included subsystem headers available.
- Runtime signals include successful family driver registration, OF match to device family, initialized completions/SMEM states, remoteproc power sequencing, and clean unregister without stale family-driver slots.
