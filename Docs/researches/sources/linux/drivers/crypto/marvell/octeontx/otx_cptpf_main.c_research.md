# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptpf_main.c

## Purpose
Implements the OcteonTX CPT Physical Function PCI driver. It handles PF probe/remove, reset and BIST checks, MSI-X mailbox interrupt registration, SR-IOV enablement, and initialization of the engine-group subsystem.

## Important APIs/Data Structures
- `otx_cpt_probe()` and `otx_cpt_remove()` are the PCI lifecycle entry points.
- `otx_cpt_device_init()` performs PF reset, BIST validation, PF type inference, VF limit discovery, and early core disablement.
- `otx_cpt_register_interrupts()` and `otx_cpt_unregister_interrupts()` manage the PF mailbox interrupt.
- `otx_cpt_sriov_configure()` ties SR-IOV enable/disable to engine-group policy and module references.
- `struct otx_cpt_device` from `otx_cptpf.h` is the central state container.

## Control Flow
- Probe allocates the PF object, enables PCI, requests BARs, establishes a 48-bit DMA mask, maps BAR0, and runs `otx_cpt_device_init()`.
- On successful hardware setup it registers mailbox MSI-X handling and initializes engine groups with `otx_cpt_init_eng_grps()`.
- When SR-IOV is enabled, it lazily creates default engine groups, enables VFs, marks engine groups read-only, and pins the module.
- Remove unwinds engine groups, interrupts, BAR mapping, regions, and the PCI device.

## Dependencies
- Uses shared mailbox protocol definitions from `otx_cpt_common.h`.
- Uses the register layout and PF register unions from `otx_cpt_hw_types.h` through included headers.
- Delegates mailbox handling to `otx_cptpf_mbox.c` and microcode/engine-group management to `otx_cptpf_ucode.c`.

## Integration Points
- Integrates the PF with the kernel PCI and SR-IOV frameworks.
- Creates the management environment that VFs depend on for mailbox communication and queue binding.
- Passes PF type and engine inventory into engine-group management, which later determines VF crypto behavior.

## Risks
- PF type inference is based on subsystem ID plus discovered engine counts; unusual hardware variants could misclassify.
- SR-IOV enablement is coupled to successful default-group creation, so firmware or group setup failures block VF availability.
- Interrupt setup is minimal and mailbox-centric; later functionality assumes the PF interrupt path is healthy.

## Test/Build Signals
- Build signal: compiles as part of the PF composite object from the OcteonTX Makefile.
- Runtime signals include clean PF probe, zero BIST errors, successful BAR mapping, working mailbox interrupts, and successful `sriov_numvfs` transitions.
