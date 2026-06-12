# Research: sources/linux/drivers/crypto/cavium/cpt/cptpf_main.c

## Purpose
- Implements the CPT physical-function PCI driver: device probe/remove, core reset, firmware loading, microcode-to-engine-group setup, interrupt registration, and SR-IOV enablement.

## Important APIs/Data Structures
- Key helpers are `cpt_disable_cores()`, `cpt_enable_cores()`, `cpt_configure_group()`, `cpt_load_microcode()`, `do_cpt_init()`, `cpt_ucode_load_fw()`, `cpt_register_interrupts()`, and `cpt_sriov_init()`.
- `struct ucode_header` describes the on-disk firmware header parsed before copying microcode into DMA memory.
- `struct cpt_device` from `cptpf.h` is the persistent PF state holder.

## Control Flow
- `cpt_probe()` validates `num_vfs`, allocates `struct cpt_device`, enables PCI resources, maps BAR0, initializes hardware, registers PF interrupts, loads AE then SE microcode via `cpt_ucode_load()`, and finally enables SR-IOV VFs.
- `cpt_ucode_load_fw()` requests firmware, parses the header, allocates coherent DMA memory, byte-swaps the payload, and calls `do_cpt_init()` to bind the image to a core group and enable those engines.
- `do_cpt_init()` temporarily marks the device not ready, disables interrupts, validates requested core counts, disables the target engines, writes UCODE base registers, configures the group, re-enables engines, and restores mailbox interrupts plus readiness.
- Teardown flows through `cpt_remove()` or `cpt_shutdown()`, with `cpt_remove()` additionally disabling cores, unloading microcode, and disabling SR-IOV.

## Dependencies
- Uses Linux PCI, firmware, interrupt, module, and DMA APIs.
- Depends on `cptpf.h`, `cpt_common.h`, and the register bitfield definitions in `cpt_hw_types.h`.

## Integration Points
- `cpt_mbx0_intr_handler()` dispatches mailbox events into `cpt_mbox_intr_handler()` from `cptpf_mbox.c`.
- Firmware images `cpt8x-mc-ae.out` and `cpt8x-mc-se.out` are external runtime dependencies.
- SR-IOV setup here is the prerequisite for the separate VF driver in `cptvf_main.c`.

## Risks
- The firmware loader assumes fixed filenames, fixed byte-swap requirements, and default core counts of 6 AE / 10 SE; mismatched firmware format or hardware capability will fail probe.
- Error handling in `cpt_probe()` skips `cpt_device_init()` return checking and relies on later stages to surface failures.
- Interrupt cleanup uses legacy MSI-X disable helpers; it is tied to this driver’s expected PCI API behavior.

## Test/Build Signals
- Build signal: this file supplies the PF module entry points and must link with mailbox support.
- Runtime signal: successful PF probe should show firmware load success, BIST pass, and SR-IOV enablement; failures will surface as firmware request errors, BIST errors, or VF enumeration failures.
