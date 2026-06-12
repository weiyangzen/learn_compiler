# Research: sources/linux/arch/powerpc/include/asm/ipic.h

## Purpose
Defines register offsets, flags, and setup hooks for the Freescale IPIC interrupt controller. It is the public architecture interface for IPIC-backed interrupt routing.

## Important APIs/Data Structures
- Initialization flags such as `IPIC_SPREADMODE_*`, `IPIC_DISABLE_MCP_OUT`, and `IPIC_IRQ0_MCP`.
- Register offsets `IPIC_*` for pending, mask, priority, vector, and error-control registers.
- `enum ipic_prio_grp` and `enum ipic_mcp_irq` classify priority groups and machine-check-related sources.
- Exported APIs: `ipic_set_default_priority()`, `ipic_get_mcp_status()`, `ipic_clear_mcp_status()`, `ipic_init()`, and `ipic_get_irq()`.

## Control Flow
- Platform code initializes the controller from a device-tree node and feature flags.
- Interrupt dispatch later asks `ipic_get_irq()` for the active source.
- MCP status helpers inspect or clear machine-check-related latched conditions.

## Dependencies
- Depends on Linux IRQ infrastructure and device-tree node handling.

## Integration Points
- Used by Freescale platform interrupt-controller setup and generic IRQ dispatch on IPIC-based systems.

## Risks
- Priority-group and spread-mode configuration can change interrupt latency or routing behavior significantly.
- Misconfigured MCP handling may hide or misreport machine-check causes.

## Test/Build Signals
- Build coverage is tied to Freescale/IPIC platforms.
- Runtime validation requires proper IRQ delivery, priority behavior, and MCP status handling.
