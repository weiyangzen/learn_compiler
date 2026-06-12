# Research: sources/linux/drivers/crypto/ccp/sev-dev.h

## Purpose
Defines the shared SEV driver state and exports the internal/public helper functions used by the PSP core, virtualization code, and optional TIO/TSM layers.

## Important APIs/Data Structures
- `struct sev_device` stores the PSP attachment, MMIO register layout, interrupt wait state, API/build numbers, command buffers, cached platform status, SNP feature information, and optional `tsmdev`/`tio_status`.
- `struct sev_misc_dev` wraps the reference-counted miscdevice used for `/dev/sev`.
- Declares `sev_dev_init()`, `sev_dev_destroy()`, `__sev_do_cmd_locked()`, `sev_pci_init()`, `sev_pci_exit()`, SNP HV_FIXED page alloc/free helpers, and TIO/TSM hooks.
- `SEV_CMDRESP_CMD`, `SEV_CMD_COMPLETE`, and `SEV_CMDRESP_IOC` describe the MMIO command/interrupt bits used in `sev-dev.c`.

## Control Flow
- This header exposes the layering: PSP core owns SEV device lifetime, command submission can be invoked both externally and internally, and optional TIO/TSM support plugs into SEV only when configured.

## Dependencies
- Pulls in device, waitqueue, miscdevice, DMA, interrupt, and PSP SEV UAPI headers.
- Depends on `struct psp_device` from `psp-dev.h` even though it avoids including that header directly here.

## Integration Points
- Shared across `sev-dev.c`, `psp-dev.c`, and the TIO/TSM sources.
- The `sev_device` fields are the stable internal contract for SEV runtime state within this driver family.

## Risks
- The header exposes many mutable fields directly, so invariants are maintained by convention inside `sev-dev.c` rather than by opaque accessors.
- Optional TIO/TSM fields can be null in many configurations; code using them must stay defensive.

## Test/Build Signals
- This header is configuration-sensitive: TIO-related declarations only become meaningful when `CONFIG_PCI_TSM` paths are present in the build.
- The waitqueue, miscdevice, and command-buffer fields indicate the main runtime subsystems that any end-to-end SEV testing will exercise.
