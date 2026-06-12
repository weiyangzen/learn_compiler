# Research: sources/linux/samples/acrn/Makefile

## Purpose
Builds the ACRN `vm-sample` user-space example and its guest payload object.

## Important APIs/Data Structures
Targets are `vm-sample`, `payload.o`, and `clean`. The build uses `$(CC)` to link `vm-sample.o payload.o` and `$(LD) -T payload.ld` to link `guest16.o` into `payload.o`.

## Control Flow
`vm-sample` depends on the host program object and the linked payload. `payload.o` depends on a linker script and guest assembly object. `clean` removes objects and the executable.

## Dependencies
Depends on `vm-sample.c`, `guest16.o`, `payload.ld`, compiler, linker, and ACRN UAPI headers available to the C source.

## Integration Points
This local Makefile supports building the ACRN sample outside the main kbuild userprog path and pairs with `vm-sample.c`.

## Risks
`clean` uses `rm *.o vm-sample` without `-f`, so it can fail when files are absent. The Makefile assumes payload build inputs exist and that the host linker can consume the linker script.

## Test/Build Signals
Successful `make` in `samples/acrn` should produce `vm-sample`. Functional testing requires `/dev/acrn_hsm` and `CONFIG_ACRN_HSM` in the Service VM.
