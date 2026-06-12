# Research: sources/linux/arch/powerpc/platforms/44x/iss4xx.c

## Purpose
Machine support for the IBM ISS 4xx simulation environment. It handles OF device population, runtime selection of UIC versus MPIC interrupt controllers, and optional SMP bring-up for 47x-class simulated systems.

## Important APIs/Data Structures
- `iss4xx_of_bus[]`: OF bus compatibility list.
- `iss4xx_init_irq()`: selects the top-level interrupt controller at runtime.
- SMP helpers `smp_iss4xx_setup_cpu()` and `smp_iss4xx_kick_cpu()` with `iss_smp_ops`.
- `define_machine(iss4xx)`: machine descriptor.

## Control Flow
- Device init probes buses and instantiates the RTC.
- IRQ init scans for the top-level controller node; if it is UIC, it installs `uic_get_irq`, otherwise it allocates and initializes an MPIC and installs `mpic_get_irq`.
- On SMP builds with 47x MMU features, the board registers MPIC-based SMP ops and uses a spin-table `cpu-release-addr` handoff to start secondary CPUs.

## Dependencies
- OF platform core, RTC helper, UIC and optionally MPIC infrastructure, SMP generic timebase helpers, 47x secondary entry code.

## Integration Points
- Unique among the 44x board files because it supports either interrupt-controller family.
- Simulation-oriented platform where DT contents decide the IRQ model.

## Risks
- Assumes spin-table secondary CPU boot and linear mapping of the release address.
- Panics if the DT lacks a recognizable top-level interrupt controller.

## Test/Build Signals
- Build signal is inclusion when `CONFIG_ISS4xx=y`.
- Runtime signals include correct IRQ-controller selection and secondary CPU bring-up in SMP simulation environments.
