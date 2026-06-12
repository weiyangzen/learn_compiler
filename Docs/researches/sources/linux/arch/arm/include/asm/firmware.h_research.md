# Research: sources/linux/arch/arm/include/asm/firmware.h

## Purpose
Struct firmware_ops A structure to specify available firmware operations.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `register_firmware_ops`.
- Important data structures include structs `firmware_ops`.
- Notable macros or constants include `__ASM_ARM_FIRMWARE_H`, `call_firmware_op`.
- Extern symbols referenced or declared here include `firmware_ops`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `register_firmware_ops` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/bug.h`.
- Struct-level dependencies visible here include `firmware_ops`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `firmware_ops`, `register_firmware_ops`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_ARM_FIRMWARE_H` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `BUG`.
