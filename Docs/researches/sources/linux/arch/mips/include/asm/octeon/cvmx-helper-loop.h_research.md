# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-helper-loop.h

## Purpose
Defines helper-layer entry points for the Octeon LOOP packet interface, which provides an internal loopback-style interface rather than an external physical medium.

## Important APIs/Data Structures
- `__cvmx_helper_loop_probe(int interface)` discovers whether the LOOP interface is present and usable.
- `__cvmx_helper_loop_enumerate(int interface)` is an inline helper that always returns `4`, documenting a fixed logical port count.
- `__cvmx_helper_loop_enable(int interface)` performs the actual bring-up after packet-input hardware is ready.

## Control Flow
The flow follows the common helper pattern: probe the interface, enumerate the port count, then enable it once the surrounding packet path is staged. This file is notable because the enumerate step is hard-coded inline rather than delegated to an implementation file, which means the four-port assumption is part of the header contract.

## Dependencies
- Has no explicit includes, but it is designed to be pulled in through `cvmx-helper.h` and share that dispatch layer.
- Depends on a matching implementation for probe and enable.
- Depends on the generic helper lifecycle where IPD is already enabled and PKO is not yet active during interface-specific enable.

## Integration Points
- Used only through the central helper interface-dispatch layer.
- Supplies the LOOP-specific branch for interface probing and enable sequencing.

## Risks
- The inline fixed enumeration is convenient but brittle if a future chip or emulation environment exposes a different LOOP port count.
- Because LOOP traffic is often used for test or internal paths, bugs here can be masked until they affect diagnostics or synthetic networking setups.

## Test/Build Signals
- The inline function gives immediate compile-time signal if prototypes drift.
- Runtime validation is whether probe succeeds and loopback traffic can traverse the expected four logical ports after enable.
