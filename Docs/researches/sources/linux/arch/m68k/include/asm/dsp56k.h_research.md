# Research: sources/linux/arch/m68k/include/asm/dsp56k.h

## Purpose
This header defines the userspace-facing control structures and ioctl numbers for the DSP56k device driver on m68k systems.

## Important APIs/Data Structures
The central data structures are `struct dsp56k_upload` for uploading DSP binaries and `struct dsp56k_host_flags` for reading or writing host flag bits. The ioctl command codes are `DSP56K_UPLOAD`, `DSP56K_SET_TX_WSIZE`, `DSP56K_SET_RX_WSIZE`, `DSP56K_HOST_FLAGS`, and `DSP56K_HOST_CMD`.

## Control Flow
The file contains no functions. User space opens the DSP device and drives control flow through ioctl commands, either uploading code, changing transfer word sizes, manipulating host flags, or triggering a host command.

## Dependencies
It depends on kernel UAPI conventions such as `__user` pointers and on a matching DSP56k driver implementation.

## Integration Points
It sits at the ABI boundary between userspace tools and the DSP56k kernel driver, especially on Atari Falcon-class hardware with a DSP host interface.

## Risks
Because the ioctl numbers are simple small integers rather than `_IO*`-encoded commands, ABI extension discipline matters. Pointer-bearing structs also mean compat and validation issues must be handled carefully by the driver.

## Test/Build Signals
Signals are successful userspace/kernel compilation against the shared ABI and correct runtime behavior of upload, host-flag, and command operations.
