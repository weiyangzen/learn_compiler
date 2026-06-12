# Research: sources/linux/arch/riscv/boot/loader.S

## Purpose
This file creates a minimal boot payload object that embeds the already-built `arch/riscv/boot/Image` binary directly into a loadable section.

## Important APIs/data structures
It defines `_start` in the `.payload` executable section and uses `.incbin "arch/riscv/boot/Image"` to splice the raw kernel image bytes into the object.

## Control flow
There is no instruction flow beyond exposing `_start` at the beginning of the embedded payload. The object is meant to be linked by `loader.lds.S` into a flat binary wrapper.

## Dependencies
It depends on the `Image` file existing before assembly and on the boot Makefile rule ordering that ensures that dependency.

## Integration points
`arch/riscv/boot/Makefile` builds `loader.o` from this source, links it using `loader.lds`, then objcopies the result into `loader.bin`.

## Risks
This file hardcodes the relative path to `Image`. Any build graph change that breaks that assumption will fail late or package stale content. Since it embeds a full binary blob, reproducibility and dependency ordering matter.

## Test/build signals
Signals are successful rebuilds when `Image` changes and a `loader.bin` that boots or loads correctly on the intended platforms.
