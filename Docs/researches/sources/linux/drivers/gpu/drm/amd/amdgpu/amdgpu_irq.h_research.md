# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_irq.h

## Purpose
`amdgpu_irq.h` declares the common interrupt data model for AMDGPU. It defines interrupt vector entries, registered source objects, source callbacks, per-device IRQ state, interrupt enable states, and public APIs for initialization, dispatch, source reference counting, IRQ domains, and MSI-X restore.

## Important APIs/Data Structures
- `enum amdgpu_interrupt_state` represents hardware enable/disable requests.
- `struct amdgpu_iv_entry` is the decoded interrupt vector passed to source processors.
- `struct amdgpu_irq_src` stores number of interrupt types, atomic enable counters, and callback functions.
- `struct amdgpu_irq_src_funcs` requires `set()` and `process()` callbacks from interrupt-generating IP blocks.
- `struct amdgpu_irq` holds client source tables, IH rings, work items, the Linux IRQ, IRQ domain, virq mapping, and retry-CAM state.
- `enum interrupt_node_id_per_aid` and `node_id_to_phys_map` map AID/XCD node IDs to physical indices.

## Control Flow
The header establishes the call contract. IP blocks allocate and initialize `amdgpu_irq_src` instances, register them with `amdgpu_irq_add_id()`, then acquire/release interrupt types through `amdgpu_irq_get()` and `amdgpu_irq_put()`. IH processing decodes raw vectors into `amdgpu_iv_entry` and routes them through registered `process()` callbacks.

## Dependencies
It includes Linux `irqdomain.h`, SoC client ID headers, and `amdgpu_ih.h`. It forward-declares `struct amdgpu_device`, keeping the header focused on IRQ-facing contracts.

## Integration Points
This header is consumed by display mode code, RAS blocks, video blocks, KFD-facing paths, IH implementations, and KMS vblank helpers. The IRQ-domain API supports GPU interrupt sources that are handled by another Linux driver while still arriving through AMDGPU IH hardware.

## Risks
`AMDGPU_IRQ_CLIENTID_MAX` is tied to `SOC15_IH_CLIENTID_MAX`; client IDs from other generations must still fit this scheme. `AMDGPU_MAX_IRQ_SRC_ID` fixes the per-client source table at 256. `enabled_types` is dynamically allocated by registration, so unregistered or partially initialized sources must not be used. Stubbed generic IRQ mask/unmask behavior is part of the C implementation contract.

## Test/Build Signals
Builds catch callback signature mismatches and missing include dependencies. Runtime tests should validate client/source ID bounds, virq creation, source enable reference counts, and decoded IV fields such as PASID, VMID, node ID, timestamp, and source data.
