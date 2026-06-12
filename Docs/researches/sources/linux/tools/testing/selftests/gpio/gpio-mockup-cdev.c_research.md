# Research: sources/linux/tools/testing/selftests/gpio/gpio-mockup-cdev.c

## Purpose
GPIO character-device helper for reading line values, setting output values, active-low mode, bias, and selecting v1/v2 UAPI.

## Important APIs/Data Structures
Uses GPIO v2 line request/value structs and v1 linehandle structs, flags for input/output/active-low/bias, and a signal wait for holding output requests.

## Control Flow
Parses options, opens a gpiochip, requests one line through v1 or v2 ioctl, either waits for termination when holding an output or reads and returns the current input value.

## Dependencies
Requires GPIO UAPI headers and accessible GPIO cdev. Shell tests send signals to release held outputs.

## Integration Points
Used by `gpio-mockup.sh`, `gpio-sim.sh`, and `gpio-aggregator.sh` for cdev-level GPIO interactions.

## Risks
Return code doubles as line value for reads, so shell callers must interpret `0/1` carefully. Bias option validation silently ignores unknown bias strings.

## Test/Build Signals
For input reads, process exit status is the line value. Setup errors return negative errno-style values.
