# Research: sources/linux/drivers/s390/char/sclp_ctl.c

## Purpose
Provides a restricted `/dev/sclp` ioctl interface for issuing selected SCCB-based SCLP commands from userspace.

## Important APIs/Data Structures
`sclp_ctl_sccb_wlist` whitelists supported command words `0x00400002` and `0x00410002`. The main operation is `SCLP_CTL_SCCB`, handled by `sclp_ctl_ioctl_sccb()`, using `struct sclp_ctl_sccb` from the ABI header.

## Control Flow
The ioctl copies a small descriptor from userspace, checks command support, allocates a DMA page SCCB, copies up to one page from the user SCCB pointer, validates that the SCCB length field was copied and is sane, sends a synchronous request, copies the resulting SCCB length back to userspace, and frees the page.

## Dependencies
Depends on misc devices, user-copy, SCLP sync requests, `asm/sclp_ctl.h`, and SCLP ABI headers.

## Integration Points
Registered as a built-in misc device named `sclp`. It exposes a controlled raw SCLP path for tooling that needs the whitelisted commands.

## Risks
The device intentionally limits command words; expanding the whitelist would increase firmware attack surface. Length validation protects against partial headers and over-copy, but userspace controls the input SCCB contents.

## Test/Build Signals
Build requires the ioctl ABI. Runtime signals include misc device presence, `-EOPNOTSUPP` for unsupported commands, `-EFAULT` for bad user buffers, and successful copied-back SCCB responses.
