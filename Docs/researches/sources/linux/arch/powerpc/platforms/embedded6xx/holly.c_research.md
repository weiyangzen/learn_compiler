# Research: sources/linux/arch/powerpc/platforms/embedded6xx/holly.c

## Purpose
Implements board support for IBM Holly/Hickory systems using the Tsi108 bridge. It handles bridge remapping, PCI setup, MPIC interrupt initialization, restart, and a machine-check recovery path for PCI config errors.

## Important APIs/Data Structures
Key routines are `holly_remap_bridge()`, `holly_init_pci()`, `holly_setup_arch()`, `holly_init_IRQ()`, `holly_restart()`, and `ppc750_machine_check_exception()`, all tied together by `define_machine(holly)`. The file also carries fixed bridge physical addresses and uses MPIC/Tsi108-specific helper APIs.

## Control Flow
Boot setup remaps bridge windows, discovers the PCI host bridge, allocates and initializes a Tsi108-flavored MPIC, optionally sets up PCI interrupt cascading, and registers restart and machine-check handlers. The machine-check path clears Tsi108 PCI config errors and redirects execution through an exception-table fixup when recovery is possible.

## Dependencies
Depends on Tsi108 PCI and interrupt support, MPIC core code, OF device discovery, and PowerPC exception-table helpers. It is also coupled to the `udbg_progress` console path for progress output.

## Integration Points
Serves as the machine descriptor endpoint for Holly boards, exposing `.discover_phbs`, `.init_IRQ`, `.get_irq`, and `.machine_check_exception`. It integrates bridge-specific behavior with the generic PowerPC PCI and exception machinery.

## Risks
The platform uses hardcoded bridge remapping knowledge and low-level exception recovery, making it sensitive to hardware revisions and firmware assumptions. Machine-check recovery is especially fragile because it assumes the fault was a recoverable PCI config-space access.

## Test/Build Signals
Build signal is successful linkage against Tsi108 and MPIC helpers. Runtime signal is that PCI enumeration works, interrupts cascade correctly, restart succeeds, and recoverable PCI config faults do not crash the system.
