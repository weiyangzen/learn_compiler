# Research: sources/linux/include/linux/seg6.h

## Purpose
This header is the kernel include wrapper for IPv6 Segment Routing uapi definitions.

## Important APIs/Data Structures
It does not define new kernel-local structures or functions. It includes `uapi/linux/seg6.h`, which supplies the ABI-visible SRv6 data types and constants.

## Control Flow
There is no executable control flow in this wrapper. Including code gains access to the uapi SRv6 definitions used for parsing, constructing, or exposing Segment Routing state.

## Dependencies
The only dependency is `uapi/linux/seg6.h`.

## Integration Points
It integrates kernel networking code with the shared ABI definitions for SRv6 headers and options. It is intended for code that wants the kernel include path while relying on uapi-defined layouts.

## Risks
Because this is a pure wrapper, the main risk is assuming it adds kernel-only validation or helpers. ABI changes must be made in the uapi header rather than here.

## Test/Build Signals
Build signals are include-path correctness and successful compilation of SRv6 users. Runtime behavior is governed by the networking code and uapi definitions included through this file.
