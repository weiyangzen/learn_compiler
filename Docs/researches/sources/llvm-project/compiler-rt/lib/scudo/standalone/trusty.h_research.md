# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/trusty.h

## Purpose
Declares the Trusty-specific `MapPlatformData` placeholder used by Scudo platform mapping APIs.

## Important APIs/Data Structures
`scudo::MapPlatformData` is defined as an empty structure when `SCUDO_TRUSTY` is active.

## Control Flow
There is no runtime control flow; inclusion is gated by `platform.h` and `SCUDO_TRUSTY`.

## Dependencies
Depends only on Scudo platform feature detection.

## Integration Points
Generic mapping signatures can accept a platform data pointer on Trusty without carrying platform-specific state.

## Risks
The empty structure encodes that no extra map metadata is available; future Trusty mapping features would require extending this contract carefully.

## Test/Build Signals
Build signal is successful inclusion with Trusty platform code. There is no standalone runtime signal.
