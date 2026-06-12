# Research: sources/linux/drivers/phy/motorola/phy-mapphone-mdm6600.c

## Purpose
This driver controls the Motorola Mapphone MDM6600 modem USB PHY through GPIO lines. It sequences modem power-up and power-down, exposes a generic PHY for USB consumers, monitors modem status GPIOs, and uses runtime PM to keep the modem awake while userspace clients need the related serial modem path.

## Important APIs/Data Structures
`struct phy_mdm6600` stores the generic PHY, PHY provider, control GPIOs, grouped mode/status/command GPIO arrays, delayed work items, completion used for status acknowledgements, and state flags for `enabled`, `running`, and `awake`. The line enums define control lines (`enable`, `power`, `reset`), boot mode lines, command lines, and status lines. Command and status enums encode MDM6600-specific request/status values such as `PHY_MDM6600_CMD_NO_BYPASS`, `PHY_MDM6600_CMD_BP_SHUTDOWN_REQ`, `PHY_MDM6600_STATUS_PHONE_CODE_AWAKE`, and `PHY_MDM6600_STATUS_SHUTDOWN_ACK`.

The exported generic PHY operations are `phy_mdm6600_init()`, `phy_mdm6600_power_on()`, and `phy_mdm6600_power_off()`.

## Control Flow
Probe allocates state, initializes delayed work and completion, obtains all required GPIO lines, registers status IRQs, and schedules deferred power-on. The deferred path sets boot mode GPIOs low, writes the NO_BYPASS command, toggles reset and power, waits for the PHY delay, marks the PHY enabled, waits up to the MDM6600 enabled delay for a status completion, then reconfigures mode1 as an out-of-band wake input.

After boot, probe enables runtime PM with autosuspend, wakes the modem once, creates the generic PHY, registers the OF PHY provider, and lets runtime PM autosuspend. PHY power-on asserts the enable GPIO and drops the PHY runtime PM reference for aggressive USB PM. PHY power-off reacquires runtime PM if enabled and deasserts the enable GPIO. Remove disables runtime PM, waits for incomplete boot if necessary, asserts reset, sends shutdown, and cancels delayed work.

## Dependencies
The driver depends on GPIO descriptor APIs, platform devices, OF matching, generic PHY, pinctrl sleep state handling, interrupts, completions, delayed work, and runtime PM. It matches `motorola,mapphone-mdm6600`.

## Integration Points
USB consumers use the generic PHY provider registered with `of_phy_simple_xlate`. Device-tree GPIO arrays provide the command, mode, and status signal groups, and named control GPIOs provide enable, power, and reset. Runtime PM is used as an integration point with clients that need the modem awake after USB suspend, especially the n_gsm serial path described in comments.

## Risks
The driver has long boot timing requirements and uses fixed sleeps and completion timeouts; changing timings can make OHCI or USB consumers access the PHY before it is ready. GPIO array ordering is part of the protocol, so incorrect device-tree ordering can send wrong commands or misread statuses. The shared mode1 GPIO changes direction after boot, so races around OOB wake setup can affect wake behavior.

## Test/Build Signals
Build signals include successful compilation when `CONFIG_PHY_MAPPHONE_MDM6600` and its GPIO/OF/PHY dependencies are enabled. Runtime signals include status log transitions through power-up, successful generic PHY provider registration, correct enable GPIO behavior on PHY power on/off, runtime suspend cancelling wake work, runtime resume restarting wake kicks, and clean shutdown status or timeout reporting on remove.
