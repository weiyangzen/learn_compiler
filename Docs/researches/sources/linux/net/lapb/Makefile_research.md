# Research: sources/linux/net/lapb/Makefile

## Purpose
This Makefile maps the `CONFIG_LAPB` option to the composite LAPB protocol object.

## Important APIs/data structures
The key rules are `obj-$(CONFIG_LAPB) += lapb.o` and `lapb-y := lapb_in.o lapb_out.o lapb_subr.o lapb_timer.o lapb_iface.o`.

## Control flow
Kbuild builds `lapb.o` when LAPB is enabled and links the five implementation objects into that composite. The object can be built into the kernel or emitted as a module according to the tristate value.

## Dependencies
Dependencies are controlled by `net/lapb/Kconfig` and the source files' networking includes. No conditional sub-objects are present.

## Integration points
The Makefile binds the public LAPB API implementation (`lapb_iface.o`) with the protocol state machine, frame encoding/decoding, output windowing, and timer handling.

## Risks
Dropping any sub-object breaks exported symbols or internal state-machine calls. Reordering is unlikely to matter for linking but changing the composite name would break module naming.

## Test/build signals
Build signals include successful built-in and modular LAPB builds and resolution of symbols shared among `lapb_in.o`, `lapb_out.o`, `lapb_subr.o`, `lapb_timer.o`, and `lapb_iface.o`.
