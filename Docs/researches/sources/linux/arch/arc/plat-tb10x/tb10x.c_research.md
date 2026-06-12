# Research: sources/linux/arch/arc/plat-tb10x/tb10x.c

## Purpose
This file registers the Abilis TB10x platform with the ARC machine-description framework using a single DT compatible string.

## Important APIs/data structures
- `tb10x_compat[]` contains the board DT identifier `abilis,arc-tb10x`.
- `MACHINE_START(TB10x, "tb10x")` publishes the machine descriptor.

## Control flow
- At early DT scan time, if the boot tree matches `abilis,arc-tb10x`, the ARC platform layer selects this machine descriptor.
- No early-init callback is provided, so the file serves only identification and binding.

## Dependencies
- Depends on the ARC machine-description framework.
- Expects matching DTs to advertise the correct compatible string.

## Integration points
- This is the platform's handshake point with generic ARC DT-based machine selection.

## Risks
- Any mismatch between DTS and `tb10x_compat[]` prevents the platform from being recognized.

## Test/build signals
- Booting a TB10x DT and observing successful machine selection is the main runtime validation.
