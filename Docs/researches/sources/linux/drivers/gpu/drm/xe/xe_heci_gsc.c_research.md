# Research: sources/linux/drivers/gpu/drm/xe/xe_heci_gsc.c

## Purpose
`xe_heci_gsc.c` creates and manages the auxiliary MEI device used for the Graphics Security Controller HECI/CSC firmware interfaces. It sets up a simple IRQ descriptor when polling is not used, publishes MMIO BAR resources to MEI, and forwards GSC/CSC interrupt bits to the generic IRQ core.

## Important APIs/Data Structures
- Public APIs are `xe_heci_gsc_init`, `xe_heci_gsc_irq_handler`, and `xe_heci_csc_irq_handler`.
- `struct heci_gsc_def` describes per-platform auxiliary device name, BAR base, BAR size, polling mode, and slow-firmware hint.
- Static platform definitions cover DG1, DG2/Battlemage, and PVC HECI2 MMIO bases.
- `heci_gsc_irq_chip` provides mask/unmask hooks for the allocated Linux IRQ descriptor.
- `xe->heci_gsc` stores the `mei_aux_device` pointer and IRQ number.

## Control Flow
- Init exits early if neither HECI GSCFI nor CSCFI is present.
- Platform selection chooses a `heci_gsc_def`; unsupported platforms warn and return success without creating a device.
- Managed cleanup is registered before resource creation so failures unwind through `xe_heci_gsc_fini`.
- If interrupts are allowed, `heci_gsc_irq_setup` allocates an IRQ descriptor and attaches the simple IRQ handler.
- `heci_gsc_add_device` allocates `mei_aux_device`, fills BAR and auxiliary device metadata, initializes it, stores it in `xe->heci_gsc.adev`, and adds it to the auxiliary bus.
- IRQ handlers filter interrupt identity bits, validate feature support and IRQ availability, then call `generic_handle_irq_safe`.

## Dependencies
- Uses Linux IRQ, PCI, auxiliary bus, and `mei_aux` APIs.
- Consumes GSC/CSC register bit macros from `regs/xe_gsc_regs.h` and platform values from `xe_platform_types.h`.
- Uses DRM logging, `xe_device_types`, and `xe_survivability_mode` to avoid IRQ setup when boot survivability mode is enabled.

## Integration Points
- Publishes an auxiliary MEI child device under the PCI device so the MEI driver can bind to GSC/CSC firmware interfaces.
- Top-level Xe interrupt handling should pass IIR values into `xe_heci_gsc_irq_handler` or `xe_heci_csc_irq_handler`.
- Device-managed cleanup deletes/uninitializes the auxiliary device and frees the IRQ descriptor.

## Risks
- BAR base/size values are platform-specific; wrong values expose invalid MMIO resources to MEI.
- `heci_gsc->adev` is assigned before `auxiliary_device_add` because notifier code needs it, so failure paths must clear it carefully.
- GSC and CSC share `xe->heci_gsc.irq`; feature flags and interrupt bits must match the active interface.
- Survivability mode suppresses IRQ setup, so downstream code must tolerate `irq < 0`.

## Test/Build Signals
- Build coverage requires MEI auxiliary and auxiliary bus definitions.
- Runtime signals include auxiliary device creation, MEI driver bind, correct BAR resource, IRQ descriptor allocation, and interrupt forwarding without unsupported-feature warnings.
