# Research: sources/linux/arch/arm/boot/dts/intel/Makefile

## Purpose
Acts as the Intel ARM DTS subtree dispatcher, delegating to narrower platform directories instead of listing DTBs directly.

## Important APIs/Data Structures
Its only build structures are `subdir-y += axm`, `ixp`, `pxa`, and `socfpga`.

## Control Flow
During Kbuild recursion, the parent ARM DTS build enters each listed Intel subdirectory, which then contributes its own `dtb-*` targets.

## Dependencies
Depends on Kbuild’s `subdir-y` semantics and on the four child directories existing with valid subordinate `Makefile`s.

## Integration Points
This file provides the Intel-specific fan-out layer beneath the top-level ARM DTS manifest. It keeps unrelated Intel ARM product families separated by subdirectory while still appearing as one vendor namespace to the parent.

## Risks
A missing `subdir-y` line silently disconnects an entire platform family from `make dtbs`. Because this file contains no direct targets, problems tend to show up as absent recursion rather than immediate make errors.

## Test/Build Signals
Build logs should show recursion into `axm`, `ixp`, `pxa`, and `socfpga`. Missing outputs from one family often trace back either to a missing child directory entry here or to failures inside the respective sub-makefile.
