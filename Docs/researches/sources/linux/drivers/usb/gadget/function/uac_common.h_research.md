# Research: sources/linux/drivers/usb/gadget/function/uac_common.h

## Purpose
This small header centralizes the maximum number of configurable sample rates shared by USB Audio Class gadget option structures.

## Important APIs and Data Structures
`UAC_MAX_RATES` is defined as 10 and is used as the fixed length for playback and capture sample-rate arrays in UAC1, UAC2, and shared audio parameter structs.

## Control Flow
There is no runtime control flow. Compile-time users include this header and allocate or iterate arrays up to `UAC_MAX_RATES`; implementations treat zero entries as terminators.

## Dependencies
The header has only include guards and no external includes.

## Integration Points
`u_audio.h`, `u_uac1.h`, and `u_uac2.h` include this file so configfs options and runtime audio setup agree on sample-rate array capacity.

## Risks
Changing the constant changes ABI-like configfs/storage expectations across multiple UAC functions. Implementations must still validate zero termination and not assume all 10 entries are populated.

## Test and Build Signals
Build signal is successful compilation of all UAC headers and functions. Runtime signal is correct handling of up to 10 configured rates, including early zero termination and rejection of unsupported sample-rate changes.
