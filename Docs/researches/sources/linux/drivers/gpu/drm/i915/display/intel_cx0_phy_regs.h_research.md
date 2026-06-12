# Research: sources/linux/drivers/gpu/drm/i915/display/intel_cx0_phy_regs.h

## Purpose
This register header defines the MMIO and internal PHY register map used by CX0 PHY code. It covers DDI clock frequency, CX0 message-bus control/status/timer, port buffer control, port clock control, TCSS mailbox registers, C10 vendor registers, PIPE-defined transmitter/common controls, C20 SRAM/VDR access, C20 context table addresses, PLL calculation bitfields, and PICA PHY configuration.

## Important APIs and Data Structures
- Port/register address macros include `DDI_CLK_VALFREQ()`, `XELPDP_PORT_M2P_MSGBUS_CTL()`, `XELPDP_PORT_P2M_MSGBUS_STATUS()`, `XELPDP_PORT_BUF_CTL1/2/3()`, `XELPDP_PORT_MSGBUS_TIMER()`, and `XELPDP_PORT_CLOCK_CTL()`.
- `__xe2lpd_port_idx()` remaps port numbers for DISPLAY_VER >= 20 register layouts where TC and non-TC ports share a second range.
- Message-bus bitfields define transaction pending/reset, command type, data/address fields, response-ready, ACK types, and error status.
- Power/clock fields define lane pipe reset, lane powerdown update/new state, ready/active power states, refclk/PCLK request and ACK bits, TBT request/ACK, DDI clock-select encodings, SSC enables, and forward-clock ungate.
- C10 macros define VDR PLL/common/TX/control/custom-width/override registers and bitfields.
- C20 macros define indirect SRAM read/write registers, VDR custom SERDES/HDMI/custom-width fields, A/B context addresses, TX/common/MPLLA/MPLLB bitfields, HDMI TMDS computation constants, and PLL field-prep helpers.

## Control Flow
- This file has no executable flow. It provides compile-time constants and field helpers used by `intel_cx0_phy.c`.
- The macros encode platform-conditional address selection based on display version and selected port.

## Dependencies
- Includes `intel_display_limits.h` for port/display limits and `intel_display_reg_defs.h` for MMIO and register bitfield helper macros.
- Depends on platform macros such as `DISPLAY_VER()`, `DISPLAY_VERx100()`, and port enums being available where the macros are expanded.

## Integration Points
- `intel_cx0_phy.c` uses the message-bus registers for PHY internal reads/writes and timeout recovery.
- PLL enable/disable paths use port buffer, port clock, DDI clock frequency, and powerdown-state definitions.
- C10 and C20 PLL state programming/readout uses the VDR and SRAM/context-address macro families.
- Thunderbolt alt-mode clocking uses TBT clock request/ACK and DDI clock-select encodings.
- ALPM LFPS and lane disable paths use PIPE-defined common and TX control fields.

## Risks
- Address remapping for DISPLAY_VER >= 20 is easy to misuse; wrong port indices would program the wrong PHY.
- Bitfield names span several hardware generations and PHY variants; applying a C10 field to C20 or vice versa can silently corrupt PHY programming.
- Timeout constants are hardware protocol assumptions; changing them can convert transient hardware latency into failures or hide real hangs.
- Some comments and include-guard closing names use CX0/CX0_REG naming inconsistently, which is cosmetic but can confuse maintenance.

## Test and Build Signals
- Build signal is successful macro expansion in CX0 PHY code for all supported platform configurations.
- Runtime register signals include successful message-bus ACKs, PLL lock/unlock, lane reset completion, powerdown update completion, and correct DDI clock readout.
- PLL table verification and CX0 modeset testing indirectly validate that the bitfield encodings produce expected port clocks.
