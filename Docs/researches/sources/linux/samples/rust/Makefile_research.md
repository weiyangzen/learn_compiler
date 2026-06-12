# Research: sources/linux/samples/rust/Makefile

## Purpose
Map Rust sample Kconfig symbols to kernel module objects and host-program subdirectories.

## Important APIs/Data Structures
Uses Kbuild `obj-$(CONFIG_...)` assignments, `ccflags-y += -I$(src)` for trace event includes, and `rust_print-y := rust_print_main.o rust_print_events.o` to compose a mixed Rust/C module.

## Control Flow
Kbuild includes each object when its config symbol is enabled and descends into `hostprogs` when `CONFIG_SAMPLE_RUST_HOSTPROGS` is set.

## Dependencies
Depends on Rust kernel build support, the sample Kconfig symbols, and C trace event compilation for `rust_print_events.o`.

## Integration Points
Connects all Rust sample source files to the kernel sample build.

## Risks
The Makefile assumes Kconfig dependencies already prevent invalid subsystem combinations.

## Test/Build Signals
Build outputs are per-sample `.o` files or modules, plus the hostprog subdir when selected.
