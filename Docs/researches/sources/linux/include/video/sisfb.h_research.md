# Research: sources/linux/include/video/sisfb.h

## Purpose
This header is the small kernel-side wrapper for the SiS framebuffer driver. It includes the public uapi SiS fb definitions and provides kernel constants for broad SiS VGA engine families.

## Important APIs/Data Structures
There are no structs or functions in this file. It defines `UNKNOWN_VGA`, `SIS_300_VGA`, and `SIS_315_VGA` family identifiers and includes `<linux/pci.h>` plus `<uapi/video/sisfb.h>` for the externally visible ioctl/data contract.

## Control Flow
The header has no control flow. SiS driver code includes it, classifies detected PCI hardware into one of the family constants, and uses the uapi definitions for user/kernel framebuffer interactions.

## Dependencies
It depends on Linux PCI definitions and the corresponding uapi header. The real behavioral contract is split between the SiS framebuffer implementation and `uapi/video/sisfb.h`.

## Integration Points
Integration is with PCI device probing and user-facing SiS framebuffer ioctls or data structures exported through the uapi include.

## Risks
The family constants are coarse; treating all devices in a family identically can miss chip-specific behavior. Because this wrapper delegates most content to uapi, changes there can affect kernel code including this header.

## Test/Build Signals
Build signals are successful inclusion with PCI and uapi headers. Runtime signals include correct PCI family classification and compatibility with userspace tools expecting SiS fb uapi definitions.
