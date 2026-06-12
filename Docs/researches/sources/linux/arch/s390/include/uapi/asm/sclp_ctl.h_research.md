# Research: sources/linux/arch/s390/include/uapi/asm/sclp_ctl.h

## Purpose
Defines a narrow ioctl ABI for issuing SCLP control operations via an SCCB pointer supplied from userspace.

## Important APIs/data structures
`struct sclp_ctl_sccb` carries a command word `cmdw` plus a 64-bit `sccb` userspace address. `SCLP_CTL_SCCB` is the single `_IOWR` command in this interface, using `SCLP_CTL_IOCTL_MAGIC`.

## Control flow
Userspace prepares an SCCB buffer, places its address into `struct sclp_ctl_sccb`, then issues `SCLP_CTL_SCCB`. The kernel-side driver interprets the command word, performs the SCLP operation, and updates the same SCCB buffer.

## Dependencies
Depends on `linux/types.h` and, via the ioctl macro, on standard ioctl definitions. Semantically it depends on the SCLP control device implementation.

## Integration points
Bridges userspace management tooling to the service-call logical processor. This is a pass-through style ABI rather than a high-level typed API.

## Risks
The interface trusts userspace to allocate and size the SCCB correctly. Because the buffer is described only by an address and not a separate length, mismatched structure expectations are a likely failure mode.

## Test/build signals
Build signal is inclusion by SCLP utilities. Runtime validation comes from successful control calls and correctly populated SCCB buffers on s390 firmware that supports the requested operation.
