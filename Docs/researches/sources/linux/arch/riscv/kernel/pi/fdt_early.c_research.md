# Research: sources/linux/arch/riscv/kernel/pi/fdt_early.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/pi/fdt_early.c`. fdt_device_is_available - check if a device is available for use @fdt: pointer to the device tree blob @node: offset of the node whose property to find Returns true if the status property is absent or set to "okay" or "ok",

## Important APIs/Data Structures
Top-level routines include `get_kaslr_seed`, `fdt_device_is_available`, `fdt_node_name_eq`, `isa_string_contains`, `early_cpu_isa_ext_available`, `fdt_early_match_extension_isa`, `fdt_for_each_subnode`, `set_satp_mode_from_fdt`.

## Control Flow
Top-level flow is organized around `get_kaslr_seed`, `fdt_device_is_available`, `fdt_node_name_eq`, with the remaining helpers covering subordinate paths and validation steps. Per-CPU or table iteration is used to aggregate state before exposing a single architecture-visible result.

## Dependencies
Primary headers: `<linux/types.h>`, `<linux/init.h>`, `<linux/libfdt.h>`, `<linux/ctype.h>`, `<asm/csr.h>`, `"pi.h"`.

## Integration Points
Within the allowed subset, `get_kaslr_seed` is referenced by `pi.h`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
