# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_irq.c

## Purpose
`amdgpu_irq.c` implements the common interrupt subsystem for AMDGPU. It initializes PCI interrupt delivery, manages interrupt source registration and reference counts, dispatches interrupt vectors decoded from IH rings, supports software delegation, restores MSI-X state after reset, and exposes an IRQ domain for GPU interrupt sources used by other drivers.

## Important APIs/Data Structures
- `amdgpu_irq_init()`, `amdgpu_irq_fini_hw()`, and `amdgpu_irq_fini_sw()` allocate/free PCI vectors, request/free the IRQ, initialize work items, and release source tables.
- `amdgpu_irq_add_id()` registers a `struct amdgpu_irq_src` under a client/source ID and allocates per-type atomics.
- `amdgpu_irq_get()`, `amdgpu_irq_put()`, `amdgpu_irq_update()`, and `amdgpu_irq_enabled()` maintain enable counts and call source `set()` callbacks.
- `amdgpu_irq_dispatch()` decodes one IV entry and calls the registered source `process()` callback or IRQ-domain path.
- `soc15_ih_clientid_name[]`, `soc_v1_0_ih_clientid_name[]`, and `node_id_to_phys_map[]` provide decode/debug mappings.

## Control Flow
Driver setup initializes the IRQ lock, chooses MSI/MSI-X or INTx based on module policy, allocates one PCI vector, initializes IH work items, and registers `amdgpu_irq_handler()`. The top-half processes the primary IH ring and marks runtime PM activity when handled. IH1, IH2, and soft IH processing run through workqueue callbacks. For each IV, dispatch decodes the entry, validates client/source IDs, optionally forwards legacy/ISP virqs through the IRQ domain, invokes a registered source processor, and falls back to KFD delivery if the interrupt was not handled.

## Dependencies
The file uses Linux PCI IRQ APIs, generic IRQ/IRQ-domain APIs, DRM vblank support, runtime PM, AMDGPU IH decode/process helpers, RAS fatal interrupt handling, KFD interrupt forwarding, and optional DC interrupt headers under `CONFIG_DRM_AMD_DC`.

## Integration Points
Display vblank, hotplug, GPU reset, RAS, KFD, ISP, and per-IP blocks register IRQ sources through this layer. Reset resume calls `amdgpu_irq_gpu_reset_resume_helper()` to restore MSI-X for VF/passthrough cases and reapply source states. External subdrivers can use `amdgpu_irq_create_mapping()` after `amdgpu_irq_add_domain()` creates a linear domain.

## Risks
Source registration rejects duplicates but does not own the lifetime of `struct amdgpu_irq_src`; callers must keep sources valid. `amdgpu_irq_put()` has RAS RMA-specific behavior that can return `-EINVAL` before normal validation. The generic IRQ chip mask/unmask hooks are stubs. Dispatch updates `processed_timestamp` only when `amdgpu_ih_ts_after()` passes, so timestamp semantics depend on IH helpers. Fini paths require hardware and software cleanup to be sequenced correctly.

## Test/Build Signals
Boot logs should show successful IRQ initialization or PCI vector allocation failures. Interrupt tests should cover vblank, hotplug, reset, RAS poison, KFD fallback, SR-IOV/passthrough MSI-X restore, and IRQ-domain delivery. Build signals include `CONFIG_DEBUG_FS`, `CONFIG_DRM_AMD_DC`, and IRQ-domain API compatibility.
