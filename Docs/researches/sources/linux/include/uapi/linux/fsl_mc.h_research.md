# Research: sources/linux/include/uapi/linux/fsl_mc.h

## Purpose
This header defines the NXP/Freescale Management Complex userspace command ioctl ABI.

## Important APIs/Data Structures
`struct fsl_mc_command` contains a little-endian 64-bit command header and seven little-endian 64-bit parameters. `FSL_MC_SEND_MC_COMMAND` is an `_IOWR` ioctl using type `'R'` and sequence `0xE0`.

## Control Flow
Userspace prepares an MC command, issues the ioctl, and the driver submits it to the Management Complex firmware, returning updated header/parameter contents.

## Dependencies
It includes `linux/types.h` for endian-qualified `__le64`.

## Integration Points
It integrates with NXP DPAA2/Management Complex drivers and userspace management utilities that need to send raw MC portal commands.

## Risks
The command payload is firmware-defined and opaque to this header. Endianness annotations matter; treating parameters as native-endian can corrupt commands.

## Test/Build Signals
Signals include driver build coverage, userspace command utility compilation, ioctl number checks, and hardware/firmware command-response tests.
