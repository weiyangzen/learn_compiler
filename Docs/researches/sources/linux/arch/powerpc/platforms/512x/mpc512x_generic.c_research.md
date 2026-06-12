# Research: sources/linux/arch/powerpc/platforms/512x/mpc512x_generic.c

## Purpose
This is the generic machine definition for simple MPC512x boards that can run solely on the shared platform layer without board-specific setup code.

## Important APIs/Data Structures
The central data is the `board[]` compatibility list and the `define_machine(mpc512x_generic)` descriptor. It relies on shared helpers from `mpc512x.h` and IPIC’s `ipic_get_irq`.

## Control Flow
`mpc512x_generic_probe()` performs only early shared initialization and always returns success once invoked on a compatible board. The machine descriptor then delegates architecture setup, IRQ initialization, normal init, and restart entirely to shared 512x routines.

## Dependencies
Depends on DT compatibility matching, shared 512x init functions, and the IPIC interrupt controller.

## Integration Points
Provides the fallback platform identity for boards compatible with `prt,prtlvt`, `fsl,mpc5125ads`, or `ifm,ac14xx`.

## Risks
The generic path assumes firmware and device tree are sufficient. Boards that require early quirks or extra setup will fail subtly if they rely on this machine entry.

## Test/Build Signals
Build success is tied to the machine descriptor and shared 512x symbols. Runtime signal is selection of the generic machine on matching DT compatibles.
