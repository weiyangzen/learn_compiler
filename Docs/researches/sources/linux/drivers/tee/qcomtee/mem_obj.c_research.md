# Research: sources/linux/drivers/tee/qcomtee/mem_obj.c

## Purpose

This file implements QCOMTEE memory objects, which wrap Linux `tee_shm` objects so QTEE can request privileged mappings of shared memory. It separates memory mapping from generic user callback dispatch to avoid letting untrusted userspace impersonate memory objects with arbitrary physical addresses.

## Important APIs/data structures

- `struct qcomtee_mem_object` embeds `struct qcomtee_object` and stores the backing `tee_shm`, physical address, and size.
- `is_qcomtee_memobj_object()` identifies memory callback objects by operation table.
- `qcomtee_memobj_param_to_object()` converts a userspace OBJREF flagged with `QCOMTEE_OBJREF_FLAG_MEM` into a QCOMTEE callback object.
- `qcomtee_memobj_param_from_object()` converts a memory object back to an OBJREF for the originating context.
- `qcomtee_mem_object_map()` returns a mapping object plus physical address, length, and permissions.

## Control flow

When an OBJREF memory parameter enters QCOMTEE, `qcomtee_memobj_param_to_object()` looks up the referenced `tee_shm` in the caller context, creates a callback object named from the shared-memory ID, and copies `shm->paddr` and `shm->size` into the wrapper. Direct dispatch of the memory object rejects all operations; mapping is handled through the primordial object. On map, `qcomtee_mem_object_map()` reuses the memory object as the mapping object by taking another object reference and returns read/write QCOM SCM permissions. Releasing the object drops the held `tee_shm` reference.

## Dependencies

This file depends on `tee_shm_get_from_id()`, `tee_shm_put()`, QCOMTEE object initialization/lifetime helpers, and Qualcomm SCM permission constants. It assumes the backing `tee_shm` has a valid physical address and size usable by QTEE.

## Integration points

`qcomtee_objref_to_arg()` in `call.c` uses this file for OBJREFs carrying `QCOMTEE_OBJREF_FLAG_MEM`. `primordial_obj.c` calls `qcomtee_mem_object_map()` for the privileged map-region operation. The generic TEE shared-memory implementation in `tee_shm.c` provides the backing `tee_shm`.

## Risks

The security model relies on mapping only objects created through this file and on the primordial map path validating argument shape. Context checks in `qcomtee_memobj_param_from_object()` prevent exporting a memory object into another context. Physical address validity depends on the shared-memory allocator; if a future allocator cannot supply contiguous physical memory, this object model would need revision. The direct dispatch function intentionally rejects operations; adding operations there would need a security review.

## Test/build signals

Build coverage requires QCOMTEE plus TEE shared memory. Runtime tests should pass a valid `tee_shm` ID as a memory OBJREF, map it through the primordial object path, verify returned physical size/perms, and ensure object release drops references. Negative tests should cover invalid SHM IDs, cross-context conversion, direct invocation of memory objects, and map calls with malformed argument lists.
