# Research: sources/linux/lib/test_hmm_uapi.h

## Purpose
- Defines the userspace ABI for the HMM device-mirror test driver, including the ioctl payload, command numbers, flags, protection result bits, and simulated memory-device types.

## Important APIs/Data Structures
- `struct hmm_dmirror_cmd` carries input address, userspace buffer pointer, page count, copied page count, and fault count.
- `HMM_DMIRROR_READ`, `WRITE`, `MIGRATE_TO_DEV`, `MIGRATE_TO_SYS`, `SNAPSHOT`, `EXCLUSIVE`, `CHECK_EXCLUSIVE`, `RELEASE`, and `FLAGS` are `_IOWR` ioctls using magic `H`.
- `HMM_DMIRROR_FLAG_FAIL_ALLOC` asks the kernel test driver to fail one allocation path.
- `HMM_DMIRROR_PROT_*` values encode snapshot results for none/read/write/zero/huge/device-private/device-coherent states.
- `HMM_DMIRROR_MEMORY_DEVICE_PRIVATE` and `HMM_DMIRROR_MEMORY_DEVICE_COHERENT` identify simulated device memory types.

## Control Flow
- The header has no executable control flow; userspace fills `hmm_dmirror_cmd`, issues an ioctl, and reads back updated counters or snapshot bytes.
- The kernel driver validates page alignment and range overflow before dispatching commands.

## Dependencies
- Includes Linux UAPI type and ioctl headers.
- Must stay synchronized with `test_hmm.c` and any userspace HMM selftests.

## Integration Points
- Installed or included by userspace tests that open `/dev/hmm_dmirror*`.
- The ioctl numbers are the contract between test binaries and the kernel module.

## Risks
- This is a UAPI header; changing struct layout, ioctl numbers, or enum values breaks existing selftest binaries.
- The comment for coherent pages is implemented by separate local/remote values, so readers should use the actual enum names rather than relying only on prose.

## Test/Build Signals
- Build signal is successful compilation of userspace and kernel code including the header.
- Runtime signal is ioctl compatibility: commands reach the expected driver switch cases and return populated `cpages`, `faults`, or snapshot bytes.
