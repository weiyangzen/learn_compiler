# Research: sources/linux/arch/powerpc/sysdev/xics/icp-hv.c

## Purpose
Implements an XICS Interrupt Presentation Controller backend that talks to a hypervisor through `plpar` hcalls instead of direct MMIO.

## Important APIs/Data Structures
The key API is `icp_hv_init()`, which installs the static `icp_hv_ops` table into the global `icp_ops`. Important operational helpers are `icp_hv_get_irq()`, `icp_hv_eoi()`, `icp_hv_set_cpu_priority()`, `icp_hv_cause_ipi()`, and `icp_hv_ipi_action()`.

## Control Flow
`icp_hv_init()` looks for a suitable XICP-compatible DT node and, if present, selects this backend. Runtime IRQ fetch issues `H_XIRR`, translates spurious or unknown vectors, pushes CPPR state for mapped interrupts, and EOIs unknown ones after masking. EOI writes go through `H_EOI`, CPU priority changes through `H_CPPR`, and IPI sends through `H_IPI`.

## Dependencies
Depends on PowerPC hypervisor-call support (`asm/hvcall.h`), the common XICS domain in `xics-common.c`, DT probing, and SMP/IPI helpers.

## Integration Points
This backend satisfies the `icp_ops` contract consumed by `xics-common.c`, enabling XICS operation in LPAR/hypervisor-managed environments.

## Risks
All runtime behavior depends on hcall success, and the file treats non-success return codes as serious warnings. Unknown vectors are masked through the common ICS path, so a mismatch between presentation and source-controller availability can complicate recovery.

## Test/Build Signals
There are no tests. Runtime signals are successful backend selection in `xics_init()` and functioning IRQ/IPI delivery under hypervisor-managed XICS.
