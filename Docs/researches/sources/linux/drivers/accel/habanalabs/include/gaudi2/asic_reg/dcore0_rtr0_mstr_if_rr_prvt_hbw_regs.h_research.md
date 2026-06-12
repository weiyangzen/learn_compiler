# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_mstr_if_rr_prvt_hbw_regs.h

## Purpose
This header defines the HBW range-register bank for the router master interface’s `private` address domain. It describes security, privilege, range minimum/maximum windows, hit accounting, and RAZWI reporting for high-bandwidth accesses.

## Important APIs/Data Structures
The file exposes 95 register-address macros over 0x4142200 through 0x4142378. The prominent groups are indexed short-range min/max registers split into low/high halves, followed by non-secure, secure, and privilege hit counters or flags, then `AW/AR_RAZWI` configuration and happened/error-response registers.

## Control Flow
There is no local code path. The programming flow is access-policy setup: define `private` HBW ranges first, then let the router enforce them while software later reads hit or RAZWI status to audit traffic.

## Dependencies
No direct includes exist. This policy block depends on the main router control registers for overall pacing and on matching LBW or alternate-domain range headers so the full access matrix is configured coherently.

## Integration Points
It integrates with `dcore0_rtr0_ctrl_regs.h` and the other listed router range headers, especially the `private` LBW peer and the opposite shared/private HBW bank.

## Risks
Address-range mistakes are the core risk: low/high half mismatches or incorrect range ordering can either block legal traffic or silently open access outside the intended `private` domain. RAZWI fields are useful, but only if software actually monitors them.

## Test/Build Signals
Useful signals are access-control tests that hit allowed and forbidden HBW ranges, plus readback of hit and RAZWI happened registers after those probes.

