# Research: sources/linux/drivers/tee/amdtee/amdtee_if.h

## Purpose
`amdtee_if.h` defines the host-to-AMD-TEE Trusted OS command interface structures. The comments state that these definitions must match the TEE-side definitions, making this a shared binary contract between the Linux driver and secure firmware.

## Important APIs/data structures
The header defines `TEE_MAX_PARAMS`, `struct memref`, `struct value`, `union tee_op_param`, and `struct tee_operation` for GP-style operation parameters. It defines parameter type constants and helper macros `TEE_PARAM_TYPE_GET()` and `TEE_PARAM_TYPES()`. Shared-memory commands use `struct tee_sg_desc`, `TEE_MAX_SG_DESC`, and `struct tee_sg_list`. Command payloads include map/unmap shared memory, load/unload TA, open/close session, and invoke command structures, each with explicit `u32` fields for handles, physical address halves, sizes, operation payloads, and return origins.

## Control flow
There is no executable control flow. AMDTEE implementation code fills these structures, sends them through the AMD secure processor/TEE call path, and reads output fields such as buffer IDs, TA handles, session info, and return origins after secure-world processing.

## Dependencies
The header includes `<linux/types.h>` for fixed-width integer types. It depends semantically on firmware using the same struct layout, alignment assumptions, parameter type encoding, scatter/gather descriptor limits, and page-alignment rules.

## Integration points
This is the low-level ABI used by AMDTEE `core`, `call`, and shared-memory pool code. It also maps Linux TEE concepts such as shared memory, TA loading, sessions, and command invocation into the AMD Trusted OS protocol.

## Risks
Any structure layout or constant mismatch with the TEE side can corrupt commands or responses. Physical addresses are split into 32-bit low/high fields and shared-memory descriptors require 4 KB alignment and size multiples. `TEE_MAX_SG_DESC` limits a mapped buffer to 64 descriptors, so callers must enforce or coalesce scatterlists before command submission.

## Test/build signals
Build success verifies the structures are visible to AMDTEE implementation code. Runtime signals include successful shared-memory map/unmap, TA load/unload, session open/close, command invocation, and coherent return-origin reporting from secure world.
