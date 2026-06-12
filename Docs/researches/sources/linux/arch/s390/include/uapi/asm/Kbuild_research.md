# Research: sources/linux/arch/s390/include/uapi/asm/Kbuild

## Purpose

Defines the userspace ABI surface for s390 `Kbuild export list`, exposing constants, structures, or export metadata that must remain stable across kernel releases.

## Important APIs/Data Structures

- The file is almost entirely declarative; its public surface is the file name itself plus any section/export semantics implied by its placement.

## Control Flow

The file is declarative rather than executable. During headers export or kernel UAPI packaging, Kbuild reads the `generic-y` list and forwards those headers into the installed include tree.

## Dependencies

It has no direct includes and therefore relies mainly on prior inclusion context or generic compiler-provided types/macros. Because it sits under `uapi`, every included dependency also affects exported ABI cleanliness and header-install compatibility.

## Integration Points

This file integrates at the kernel/userspace boundary. Tools, runtimes, hypervisors, or management utilities compile against the exported constants and structures here, while the corresponding s390 kernel subsystem must interpret them without breaking field order, size, or ioctl numbering.

## Risks

This is exported ABI, so renaming fields, changing sizes, or reassigning ioctl numbers can break existing userspace even when the kernel still builds.

## Test/Build Signals

A concrete build signal is successful `headers_install`/UAPI export, which should copy every `generic-y` entry without missing-header diagnostics. The source itself is 4 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
