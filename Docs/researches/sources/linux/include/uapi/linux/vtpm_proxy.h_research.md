# Research: sources/linux/include/uapi/linux/vtpm_proxy.h

## Purpose
Defines the vTPM proxy ioctl ABI for creating proxy TPM devices and controlling locality.

## Important APIs/data structures
Exports `enum vtpm_proxy_flags`, `struct vtpm_proxy_new_dev`, `VTPM_PROXY_IOC_NEW_DEV`, and TPM locality command constants.

## Control flow
A management process issues `VTPM_PROXY_IOC_NEW_DEV` with flags and receives identifiers/file descriptors for a new proxy device, then participates in TPM command forwarding including locality control.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`.

## Integration points
Used by virtual TPM managers, TPM emulators, and virtualization stacks wiring guest TPM devices to user-space backends.

## Risks
File descriptor ownership, locality handling, and flag negotiation affect TPM isolation and correctness. ABI field changes would break management tools.

## Test/build signals
Signals include vTPM proxy device creation, TPM command pass-through, locality command handling, and user-space ioctl compile tests.
