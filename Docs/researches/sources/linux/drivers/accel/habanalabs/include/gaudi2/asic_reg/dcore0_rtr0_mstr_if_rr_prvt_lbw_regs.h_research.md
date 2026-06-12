# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_mstr_if_rr_prvt_lbw_regs.h

## Purpose
This header defines the LBW range-register bank for the router master interface’s `private` address domain. It is the low-bandwidth counterpart to the HBW range headers and captures access windows, hit state, and RAZWI reporting.

## Important APIs/Data Structures
The API is an 83-register address map across 0x4142600 through 0x4142748. It includes indexed short security-range minima and maxima, non-secure/secure/private hit indicators, and `AW/AR_RAZWI` control plus happened/error-response registers for the LBW path.

## Control Flow
There is no code in the header. The operational flow is to establish `private` LBW access windows during router setup and then inspect the hit or RAZWI registers while traffic flows.

## Dependencies
Compile-time dependencies are absent. Semantically it depends on the main router control block and on the paired HBW range header so both bandwidth domains enforce compatible policy.

## Integration Points
It integrates with `dcore0_rtr0_ctrl_regs.h`, the `private` HBW range peer, and the opposite shared/private LBW range bank.

## Risks
As with the HBW version, the main risk is malformed range programming. Because LBW registers use a compact single-word naming scheme instead of low/high pairs, callers must not accidentally reuse HBW helpers that expect 64-bit split programming.

## Test/Build Signals
Strong signals are boundary tests across allowed/forbidden LBW addresses and inspection of hit/RAZWI state after those accesses.

