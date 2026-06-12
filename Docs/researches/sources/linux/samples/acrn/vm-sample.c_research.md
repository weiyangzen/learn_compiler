# Research: sources/linux/samples/acrn/vm-sample.c

## Purpose
Demonstrates launching a simple user VM through the ACRN hypervisor service module from a privileged Service VM.

## Important APIs/Data Structures
Uses `/dev/acrn_hsm`, ACRN ioctls (`ACRN_IOCTL_CREATE_VM`, `SET_MEMSEG`, `SET_VCPU_REGS`, `CREATE_IOREQ_CLIENT`, `START_VM`, `ATTACH_IOREQ_CLIENT`, `NOTIFY_REQUEST_FINISH`, `PAUSE_VM`, `DESTROY_*`), `struct acrn_vm_creation`, `acrn_vm_memmap`, `acrn_vcpu_regs`, `acrn_io_request`, and `acrn_ioreq_notify`.

## Control Flow
`main` allocates 1 MiB aligned guest RAM, opens HSM, creates a VM, maps memory, copies `guest16`, initializes real-mode vCPU registers, creates an IO request client, starts the VM, then loops attaching the client and handling port I/O requests until SIGINT triggers `vm_exit`.

## Dependencies
Depends on Linux ACRN UAPI, a working ACRN Service VM, compiled `guest16` payload symbols, POSIX memory allocation, signals, and ioctl support.

## Integration Points
Pairs with `samples/acrn/Makefile` and guest payload objects. It exercises the ACRN kernel driver ABI and is useful as a minimal VM-management userspace client.

## Risks
Many ioctl return values are printed but not checked before subsequent use. `open` failure is not handled, signal handler calls non-async-signal-safe ioctl operations, and the sample assumes one layout and simple port I/O handling.

## Test/Build Signals
Build requires ACRN headers and payload objects. Runtime signals are successful VM creation/start messages and port I/O prints; failures usually show negative ioctl return codes or missing `/dev/acrn_hsm`.
