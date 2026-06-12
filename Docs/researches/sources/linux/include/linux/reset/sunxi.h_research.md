# Research: sources/linux/include/linux/reset/sunxi.h

## Purpose
This header declares the initialization entry point for Allwinner sun6i reset support. It is a small platform-facing contract for early reset-controller setup.

## Important APIs/data structures
The only API is `void __init sun6i_reset_init(void);`. The file defines no data structures or constants.

## Control flow
The expected flow is an early platform init path invoking `sun6i_reset_init()` once before dependent devices need reset controls. Implementation details live outside this header.

## Dependencies
The declaration depends on the kernel `__init` annotation being available from the includer context.

## Integration points
It integrates sunxi platform setup with reset-controller initialization for sun6i-style hardware.

## Risks
The main risk is initialization ordering. Missing or late calls can prevent device drivers from acquiring reset controls during probe.

## Test/build signals
Signals include sunxi build/link coverage, early boot reset initialization, and successful probe of devices that request sun6i reset lines.
