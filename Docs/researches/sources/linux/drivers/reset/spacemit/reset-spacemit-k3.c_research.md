# Research: sources/linux/drivers/reset/spacemit/reset-spacemit-k3.c

## Purpose
Defines SpacemiT K3 reset descriptor tables and auxiliary-driver IDs for K3 CCU reset domains.

## Important APIs/Data Structures
The file provides `ccu_reset_data` arrays for MPMU, APBC, APMU, and DCIU domains, wraps them in `ccu_reset_controller_data`, and uses `K3_AUX_DEV_ID()` to bind domain names to tables.

## Control Flow
Runtime control is delegated to `spacemit_reset_probe()` and common assert/deassert mask updates. Auxiliary match data selects the table for the probed K3 CCU reset domain.

## Dependencies
Depends on `spacemit,k3-resets.h`, K3 syscon register definitions, the common SpacemiT reset header, module support, and auxiliary bus infrastructure.

## Integration Points
Auxiliary device names include `spacemit_ccu.k3-mpmu-reset`, `k3-apbc-reset`, `k3-apmu-reset`, and `k3-dciu-reset`. Consumers use K3 reset binding IDs indexed into these tables.

## Risks
The APMU table is broad and includes CPU, display, storage, PCIe, and peripheral reset bits, increasing the cost of descriptor mistakes. There is no status feedback or delay handling.

## Test/Build Signals
Build requires K3 CCU/register headers. Runtime checks should confirm each auxiliary domain registers and that assert/deassert masks match hardware state transitions.
