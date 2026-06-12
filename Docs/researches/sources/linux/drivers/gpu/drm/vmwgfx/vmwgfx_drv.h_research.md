# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_drv.h

## Purpose
`vmwgfx_drv.h` is the central private header for the vmwgfx driver. It defines driver version constants, resource and memory-manager identifiers, core structures, inline register/FIFO helpers, feature predicates, logging macros, and cross-module function prototypes for the driver's BO, resource, KMS, FIFO, execbuf, IRQ, surface, context, shader, MOB, overlay, PRIME, host message, mksstat, and dirty-tracking subsystems.

## Important APIs and Data Structures
- `struct vmw_private` is the main device-private object embedded around `struct drm_device`; it stores PCI identity, BAR mappings, VRAM/FIFO/memory limits, capabilities, display state, locks, resource idrs/lists, object device, fence/IRQ state, command context, PM state, TTM state, FIFO/command-buffer managers, devcaps, VKMS, and mksstat state.
- `struct vmw_resource` is the base hardware resource object with refcounting, device id, guest-memory attachment, pin state, resource vtable, MOB tree node, LRU node, binding node, dirty tracker, and destruction callbacks.
- `struct vmw_surface_metadata` and `struct vmw_surface` describe SVGA surfaces and carry the cursor snooper used by legacy cursor paths.
- `struct vmw_fifo_state` stores FIFO command-buffer memory, capability, and synchronization state.
- `struct vmw_sw_context` tracks execbuf validation state, bounce buffers, resource caches, relocations, staged bindings, DX query state, command-buffer resources, and validation context.
- `struct vmw_user_object` abstracts either a vmwgfx surface or buffer object for KMS and ioctl code.
- Inline helpers include `vmw_priv()`, `vmw_write()`, `vmw_read()`, shader-model predicates, FIFO capability access, Cursor Bypass 3 checks, FIFO memory read/write, fence read/write, IRQ status access, and resource reference wrappers.

## Control Flow
As a header, this file organizes data and declarations rather than executing a standalone flow. It supports driver load by defining the state `vmwgfx_drv.c` initializes, supports command submission by exposing FIFO and execbuf APIs, supports KMS by exposing KMS entry points and cursor snoop prototypes, and supports resource lifecycles by declaring lookup, reserve, validate, dirty, and unreference helpers. Register access flows through `vmw_write()`/`vmw_read()`, which dispatch between SVGA3 MMIO and SVGA2 indexed I/O. FIFO accessors are only valid on non-SVGA3 paths and use `READ_ONCE`/`WRITE_ONCE`.

## Dependencies
This header depends heavily on Linux DRM core headers, TTM BO/TT/placement/execbuf utilities, Linux suspend/sync/hashtable headers, vmwgfx fence/register/validation headers, and the vmwgfx UAPI header. It intentionally includes `vmwgfx_drm.h` last because of UAPI dependency constraints noted in the file.

## Integration Points
Almost every vmwgfx subsystem includes this header to share `struct vmw_private`, resource types, constants, and function prototypes. It is the contract between top-level driver loading, memory management, FIFO command submission, KMS, overlay, PRIME, contexts, surfaces, shaders, streamoutput, command-buffer resources, COTables, CPU blits, host messaging, mksstats, and dirty tracking. The inline hardware helpers are called by device setup, cursor code, FIFO/fence/IRQ logic, and capability export.

## Risks
- Because this is a broad private header, adding includes or fields can trigger large rebuilds and dependency cycles.
- `vmw_write()`/`vmw_read()` select access method by `pci_id`; incorrect initialization of `pci_id`, `rmmio`, or `io_start` affects all register access.
- FIFO memory helpers `BUG_ON(vmw_is_svga_v3())`, so accidental use on SVGA3 is fatal.
- Many prototypes expose lifecycle-sensitive objects such as resources, BOs, contexts, and MOBs; callers must honor reservation, refcounting, pinning, and dirty-tracking contracts that are not enforced by the type system.
- `vmw_devcap_get()` from `vmwgfx_devcaps.h` depends on `struct vmw_private::devcaps`; this header makes that field globally visible, so direct access can bypass safety checks.

## Test and Build Signals
Build signals include clean compilation of all vmwgfx translation units that depend on this header, with configurations covering compat ioctls, mksstats, SVGA2, SVGA3, and different architectures. Runtime signals come from any path using the shared structures: PCI probe, register access, FIFO/fence operation, KMS modeset, cursor updates, execbuf validation, surface/context/shader ioctls, PRIME import/export, suspend/resume, and unload cleanup. Header changes should be validated with both compile-only coverage and smoke tests that exercise register/FIFO helpers on the relevant virtual hardware generation.
