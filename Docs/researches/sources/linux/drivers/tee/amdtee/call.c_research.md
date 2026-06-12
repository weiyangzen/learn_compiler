# Research: sources/linux/drivers/tee/amdtee/call.c

## Purpose
`call.c` translates generic TEE parameters and AMD-TEE driver requests into PSP TEE command structures. It is the AMD secure processor command boundary for loading/unloading TAs, opening/closing sessions, invoking commands, and mapping/unmapping shared memory.

## Important APIs/Data Structures
The important exported functions are `handle_load_ta()`, `handle_unload_ta()`, `handle_open_session()`, `handle_close_session()`, `handle_invoke_cmd()`, `handle_map_shmem()`, and `handle_unmap_shmem()`. Internal helpers convert between `struct tee_param` and `struct tee_operation`. A global `ta_list` of `struct amdtee_ta_data` with `ta_refcount_mutex` deduplicates TA loads by handle.

## Control Flow
Open-session flow converts GP parameters, calls `TEE_CMD_ID_LOAD_TA`, records/increments the TA refcount, then calls `TEE_CMD_ID_OPEN_SESSION`. Invoke flow validates the session, converts params, calls `TEE_CMD_ID_INVOKE_CMD`, and copies output values/memref sizes back. Shared-memory mapping validates page alignment, builds a PSP scatter/gather command from kernel virtual addresses via `__psp_pa()`, calls `TEE_CMD_ID_MAP_SHARED_MEM`, and returns a PSP buffer ID. Unload decrements the global TA refcount and only sends `TEE_CMD_ID_UNLOAD_TA` when the count reaches zero.

## Dependencies
The file depends on `psp_tee_process_cmd()`, PSP physical-address translation, command structs from `amdtee_if.h`, TEE parameter attributes, page-size alignment, and local `get_buffer_id()` for memref conversion.

## Integration Points
`core.c` calls these wrappers from TEE device operations. `shm_pool.c` indirectly reaches `handle_map_shmem()` and `handle_unmap_shmem()` through `amdtee_map_shmem()` and `amdtee_unmap_shmem()`.

## Risks
The driver assumes AMD-TEE value parameters only use `a` and `b`; value `c` is discarded. The TA refcount list is global, so mismatched load/unload sequencing affects all contexts. Map commands require page-aligned virtual addresses and sizes; violations fail at runtime. `handle_load_ta()` returns zero even when the TEE return code reports failure, so callers must inspect `arg->ret`.

## Test/Build Signals
Build needs PSP TEE command definitions and the TEE core. Runtime validation should cover bad param attributes, memref buffer ID propagation, TA load/open failure cleanup, repeated opens sharing one TA handle, final unload only after last close, and PSP status-to-kernel error conversion.
