# Research: sources/linux/drivers/s390/char/vmcp.c

## Purpose
`vmcp.c` implements the `/dev/vmcp` misc device for issuing z/VM Control Program commands through diagnose code 8. It accepts privileged command writes, stores the CP response in a per-open buffer, and provides ioctls for response code and buffer sizing.

## Important APIs/Data Structures
`struct vmcp_session` holds the response buffer, configured buffer size, CMA allocation flag, response size, CP response code, and a mutex. Global state includes the `vmcp` debug feature area, configurable `vmcp_cma_size`, and the reserved CMA area used for larger contiguous response buffers. `vmcp_fops` implements open, release, read, write, and ioctl.

## Control Flow
Early boot parses `vmcp_cma=` and `vmcp_cma_reserve()` reserves contiguous memory only under z/VM. Open requires `CAP_SYS_ADMIN`, initializes a session with a one-page default buffer, and marks the file nonseekable. Write rejects commands longer than 240 bytes, duplicates a NUL-terminated command, lazily allocates a response buffer, logs the command, calls `cpcmd()`, stores the response size and CP return code, and resets file position. Read returns the current response buffer through `simple_read_from_buffer()`. Ioctls return the CP code, set a new response buffer size, or return response size.

## Dependencies
The file depends on z/VM detection through `machine_is_vm()`, CP command execution through `cpcmd()`, miscdevice APIs, debug feature APIs, capabilities, user-copy helpers, mutexes, CMA reservation/allocation, and page allocator helpers.

## Integration Points
`device_initcall(vmcp_init)` registers the misc device only when running under z/VM. Userspace management tools use writes to issue CP commands and reads/ioctls to retrieve responses and return codes. Early architecture setup can call `vmcp_cma_reserve()` to reserve contiguous response memory.

## Risks
CP command execution is privileged but powerful; `CAP_SYS_ADMIN` is the main userspace gate. Diagnose 8 needs contiguous real storage for responses, so buffer allocation falls back from CMA to buddy allocation and may fail for large sizes. `VMCP_SETBUF` accepts sizes up to order 8 and frees any existing response. Session locking serializes command, response, and ioctl state per open file.

## Test/Build Signals
Build coverage requires s390 z/VM CP command and CMA support. Runtime signals include no device registration outside z/VM, open failing without `CAP_SYS_ADMIN`, successful command write/read cycles, `VMCP_GETCODE` and `VMCP_GETSIZE` returning values from the last command, `VMCP_SETBUF` accepting valid sizes and rejecting zero or overly large values, and large responses using CMA when available.
