# Research: sources/linux/drivers/accel/habanalabs/common/habanalabs.h

## Purpose
This header is the central internal contract for the common HabanaLabs Linux driver code. It defines global constants, feature flags, enums, core data structures, register/polling macros, per-device state, firmware loader state, MMU and queue abstractions, and the ASIC callback table that binds common code to chip-specific implementations.

## Important APIs/data structures
- Global device and protocol constants:
  - reset and timeout knobs such as `HL_HARD_RESET_MAX_TIMEOUT`, `HL_FW_STATUS_POLL_INTERVAL_USEC`, `HL_CPUCP_*_TIMEOUT_USEC`
  - MMAP encoding helpers such as `HL_MMAP_TYPE_*`
  - queue sizing constants such as `HL_QUEUE_LENGTH`, `HL_CQ_LENGTH`, `HL_EQ_LENGTH`
  These constants shape behavior across the common driver.
- Firmware-related enums and structures:
  - `enum hl_fw_component`
  - `enum hl_fw_types`
  - `struct static_fw_load_mgr`
  - `struct fw_response`
  - `struct dynamic_fw_load_mgr`
  - `struct pre_fw_load_props`
  - `struct fw_image_props`
  - `struct fw_load_mgr`
  These provide the state model consumed by `firmware_if.c`.
- Device integration surface:
  - `struct hl_asic_funcs`
  This callback table is the main internal API between generic code and ASIC-specific backends. It includes lifecycle hooks, DMA and queue operations, MMU operations, firmware loading hooks, register accessors, context operations, debug hooks, and policy helpers.
- Core runtime state:
  - `struct hl_device`
  This aggregates PCI BAR mappings, queue objects, memory pools, MMU state, firmware loader state, reset/error tracking, heartbeat info, firmware versions, feature flags, and other per-device controls.
- Supporting infrastructure used by firmware and queueing code:
  - `struct pci_mem_region`
  - `struct hl_hw_queue`
  - `struct hl_cq`
  - `struct hl_eq`
  - `struct hl_ctx`
  - `struct asic_fixed_properties`
  - `struct hl_error_info`
  - `struct hl_reset_info`
  These define the state that common subsystems exchange through `hl_device`.
- Register access and polling macros:
  - `RREG32`, `WREG32`, `WREG32_P`, `RMWREG32`, `RREG32_MASK`
  - `hl_poll_timeout`, `hl_poll_timeout_elbi`
  - `hl_poll_reg_array_timeout`, `hl_poll_timeout_memory`
  These macros standardize MMIO access and repeated timeout polling in common code.

## Control flow
This header does not implement executable logic directly, but it defines the control skeleton used by the common driver. Typical flow starts with allocation/population of `struct hl_device`, installation of an ASIC-specific `struct hl_asic_funcs`, and initialization of shared state such as memory managers, queue arrays, MMU configuration, firmware loader fields, and register mappings.

During bring-up, common code reads configuration and capability fields from `asic_fixed_properties`, firmware preload parameters from `fw_load_mgr`, and runtime feature flags from `hl_device`. It then calls through `hl_asic_funcs` for chip-specific work: early/late init, queue setup, register access, MMU invalidation, firmware image loading, interrupt enablement, and context management. Polling and register macros from this header provide the common synchronization primitives that tie those callbacks together.

At runtime, command submission, firmware CPU messaging, reset handling, power/clock management, memory mapping, and debug paths all exchange state through `hl_device`. Structures in this header make that possible by co-locating queue pointers, locks, firmware protocol state, error capture, and feature flags in a single per-device object. The common code therefore uses this header as its shared state machine definition even when the actual logic lives in multiple `.c` files.

## Dependencies
- External protocol and UAPI headers:
  - `linux/habanalabs/cpucp_if.h`
  - `../include/common/qman_if.h`
  - `../include/hw_ip/mmu/mmu_general.h`
  - `uapi/drm/habanalabs_accel.h`
- Kernel subsystems:
  - character devices, IRQ handling, DMA mapping, scatterlists, hash tables, debugfs, synchronization primitives, eventfd, genalloc, scheduling, CoreSight, dma-buf, and DRM.
- Internal common modules referenced by forward declarations or embedded structures, including MMU, command submission, queues, debug, reset, and security support.
- ASIC-specific implementations must conform to the signatures defined in `struct hl_asic_funcs`, so this header is also a compile-time dependency for all backend implementations.

## Integration points
- `firmware_if.c` depends directly on:
  - firmware-related structures in `fw_load_mgr`
  - `hl_device` firmware version fields and flags
  - `hl_asic_funcs` hooks like `send_cpu_message`, `init_firmware_loader`, and `load_firmware_to_device`
  - polling and register macros
- Queueing, MMU, reset, and debug code use the same `hl_device` object and many of the same constants/macros, so the header is the integration hub across common driver subsystems.
- ASIC backend files implement `struct hl_asic_funcs` and fill `asic_fixed_properties`, making this header the narrow waist between generic and chip-specific code.
- Userspace-visible behavior is indirectly shaped here through embedded UAPI-related data and driver policies such as queue capabilities, mmap encoding, interrupt IDs, timeout defaults, and reset flags.

## Risks
- The header centralizes a very large amount of mutable driver state in `struct hl_device`. This increases coupling and raises the risk of subtle cross-subsystem regressions when fields or semantics change.
- Many fields are plain flags or counters without encapsulation. Correctness depends on calling code respecting locking and lifecycle rules that are not enforced by the type system.
- The `struct hl_asic_funcs` surface is broad. Interface drift between common code and a backend implementation can compile but still fail semantically if a callback is partially implemented or follows different assumptions.
- Macro-heavy register and polling helpers improve call-site brevity but can obscure side effects and make debugging type/ordering issues harder.
- Timeout and sizing constants in this header act as policy defaults across the driver. Changes here can have broad behavioral impact on boot robustness, reset latency, or runtime responsiveness.
- The firmware loader structures are a union of static and dynamic loader state. Callers must respect the selected protocol; misuse of the inactive branch can produce stale or nonsensical state.

## Test/build signals
- Build signal: because this header is included broadly, compile success across the HabanaLabs common and ASIC-specific source sets is a strong indicator that signatures, embedded structs, and macros remain coherent.
- Interface signal: changes to `struct hl_asic_funcs`, `struct hl_device`, or firmware-loader structs will typically force recompilation of dependent modules and expose integration breaks quickly.
- Runtime signal: many fields defined here back logging, traceability, and status reporting in `.c` files, especially firmware boot logs, heartbeat timestamps, reset state, and queue/interrupt state.
- No direct tests live in the header. Verification is indirect through downstream compilation, hardware bring-up, reset and firmware-load scenarios, and subsystem behaviors that consume these definitions.
