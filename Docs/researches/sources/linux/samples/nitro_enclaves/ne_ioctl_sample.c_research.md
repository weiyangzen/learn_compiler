# Research: sources/linux/samples/nitro_enclaves/ne_ioctl_sample.c

## Purpose

Userspace Nitro Enclaves lifecycle sample showing ioctl creation, resource assignment, image loading, and enclave start.

## Important APIs and Data Structures

Uses `/dev/nitro_enclaves`, NE ioctls such as `NE_CREATE_VM`, enclave fd operations for vCPU and memory-region setup, hugepage `mmap`, pthread polling, eventfd, vsock heartbeat constants, and `linux/nitro_enclaves.h` UAPI structures.

## Control Flow

The sample opens the NE device, creates an enclave VM slot, starts a poll thread on the enclave fd, allocates hugepage-backed memory regions, loads the enclave image into those regions, configures enclave resources through ioctls, starts the enclave, waits to keep it alive, and cleans up resources.

## Dependencies

Depends on the Nitro Enclaves kernel driver, configured enclave CPU pool, hugetlb pages on the right NUMA node, pthreads, vsock-related UAPI, and a valid enclave image path.

## Integration Points

Built by the standalone Makefile as `ne_ioctl_sample`; used after configuring the NE module and hugepages to exercise the driver ioctl ABI.

## Risks

Requires platform-specific Nitro Enclaves support; CPU pool and hugepage NUMA mismatch cause ioctl failures; the sample is long-running by design; partial setup failures must close fds/unmap memory to avoid leaks.

## Test and Build Signals

Build with `-lpthread`. Runtime signals include successful VM creation, memory and vCPU ioctl success, image load heartbeat/progress, enclave start, poll thread events, and driver logs without NE errors.
