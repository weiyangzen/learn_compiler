# Research: sources/linux/include/linux/seg6_hmac.h

## Purpose
This header wraps the uapi definitions for SRv6 HMAC support.

## Important APIs/Data Structures
It defines no new local functions or structures. Including it exposes `uapi/linux/seg6_hmac.h` to kernel code.

## Control Flow
There is no control flow in this file. SRv6 code uses the included ABI constants and structures when handling HMAC-related configuration or packet metadata.

## Dependencies
The only dependency is `uapi/linux/seg6_hmac.h`.

## Integration Points
It integrates SRv6 HMAC kernel logic with the user-space ABI for HMAC key or algorithm configuration.

## Risks
The wrapper does not enforce cryptographic policy or validate keys. Consumers must ensure correct algorithm handling, key lifetime, and netlink validation.

## Test/Build Signals
Build signals are limited to successful inclusion by SRv6 HMAC users. Runtime signals come from SRv6 HMAC configuration and packet-authentication tests in the consuming code.
