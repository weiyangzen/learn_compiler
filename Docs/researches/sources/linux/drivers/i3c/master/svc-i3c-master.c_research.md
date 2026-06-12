# Research: sources/linux/drivers/i3c/master/svc-i3c-master.c

## Purpose
This file implements the Silvaco I3C master driver, including I3C/I2C transfers, CCC commands, DAA, IBI and Hot-Join handling, runtime PM, and platform quirks for compatible controllers such as Nuvoton NPCM845.

## Important APIs/Data Structures
Register macros cover master configuration/control/status, IBI rules, interrupt masks, FIFO data/control, and dynamic address registers. `struct svc_i3c_master` stores the I3C master controller, MMIO base, saved PM registers, address slots, device descriptors, transfer queue, IBI slot table, clocks, locks, quirks, enabled event bits, and cached `MCONFIG`. `struct svc_i3c_xfer` and `struct svc_i3c_cmd` model queued multi-command transfers. `svc_i3c_master_ops` exposes the I3C core callbacks.

## Control Flow
Probe maps registers, gets clocks, finds `fast_clk`, requests the main IRQ, initializes queues/IBI slots, enables runtime PM, resets hardware, and registers the master. Bus init computes MCONFIG timing fields for pure and mixed I3C modes, writes the controller dynamic address, and sets HDR-DDR capability. Transfers are serialized by `master->lock` and a spinlocked queue; the active transfer is executed synchronously in `svc_i3c_master_start_xfer_locked()` by issuing start-address requests, reading/writing FIFO data, handling arbitration/IBIWON/NACK cases, and emitting STOP or DDR force-exit when needed.

## Dependencies
The driver depends on Linux clocks, pinctrl PM, runtime PM, platform/OF, I3C master APIs, I2C message definitions, completions, polling helpers, and generic IBI pools.

## Integration Points
The driver binds `silvaco,i3c-master-v1` and `nuvoton,npcm845-i3c`. It integrates with the I3C core for DAA, CCC, private I3C transfers, I2C transfers, IBI pool management, hotjoin enable/disable, and open-drain speed selection. Hot-Join schedules DAA on the master's workqueue.

## Risks
Several hardware quirks materially change behavior: FIFO-empty prefill, false slave-start filtering, and DAA corruption skew workaround. IBI handling runs in IRQ context with SCL held low and uses polling deadlines, so latency matters. `enabled_events` mixes bitmask and increment/decrement behavior for IBI/hotjoin tracking, which should be reviewed carefully. DDR mode is constrained by FIFO size and even command/data handling.

## Test/Build Signals
Build coverage needs Silvaco/Nuvoton OF match data, PM, pinctrl, and I3C core support. Runtime signals include successful DAA including IBIWON handling, IBI rules programming, client IBI delivery, hotjoin-triggered DAA, SDR and DDR transfer behavior, runtime suspend/resume restoring `MCONFIG` and `MDYNADDR`, and quirk-specific paths on NPCM845.
