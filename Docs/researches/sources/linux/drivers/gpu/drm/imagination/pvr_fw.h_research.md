# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw.h

## Purpose
`pvr_fw.h` defines the firmware abstraction layer shared by processor-specific firmware loaders, firmware memory users, and core driver subsystems. It describes firmware objects, the firmware heap, processor operations, and global firmware allocation state.

## Important APIs/data structures
Primary structs are `pvr_fw_object`, `pvr_fw_defs`, `pvr_fw_mem`, and `pvr_fw_device`. The public API covers firmware validation/init/fini, boot waiting, hard reset, firmware heap sizing, layout and segment lookup, firmware cleanup commands, firmware-object creation/mapping/destruction, DMA and firmware-address lookup, and ELF command-stream processing.

## Control flow
The core firmware code fills `pvr_fw_device`, chooses a `pvr_fw_defs` table, and then all later FW memory objects are allocated through the helpers declared here. Processor-specific files implement `init`, `fw_process`, `vm_map`, `vm_unmap`, address translation, wrapper init, and IRQ operations. Consumers typically create a `pvr_fw_object`, use `pvr_fw_object_get_fw_addr()` to embed firmware addresses in FWIF structures, and eventually call cleanup or destruction helpers.

## Dependencies
The header includes firmware metadata, firmware trace state, GEM wrappers, DRM memory-manager nodes, and Linux integer types. It forward-declares `pvr_device`, `pvr_file`, and `pvr_vm_context` to keep coupling low while exposing cross-subsystem APIs.

## Integration points
Firmware objects are used by CCBs, contexts, free lists, HWRTs, trace buffers, power sync objects, runtime config, and cleanup requests. Processor-specific implementation files provide the external `pvr_fw_defs_meta`, `pvr_fw_defs_mips`, and `pvr_fw_defs_riscv` tables consumed by `pvr_fw_init()`.

## Risks
The header encodes strong lifetime contracts: `pvr_fw_object_create_and_map*()` callers must unmap CPU mappings, while `pvr_fw_object_create()` returns already unmapped objects. `fw_addr_offset` is valid only after firmware mapping. Address translation semantics differ by processor, so users must not derive firmware addresses manually. Reset init callbacks can run multiple times and must remain idempotent.

## Test/build signals
Build coverage should catch missing processor definitions, FWIF structure declarations, and inline helper type mismatches. Runtime signals include valid nonzero firmware addresses, correct cleanup command payloads for contexts/HWRT/free lists, and no nonempty firmware object list at finalization.
