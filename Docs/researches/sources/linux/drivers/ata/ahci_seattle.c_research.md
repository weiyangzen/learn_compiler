# Research: sources/linux/drivers/ata/ahci_seattle.c

## Purpose
`ahci_seattle.c` is the AMD Seattle AHCI platform driver. Its distinguishing feature is optional SGPIO LED support: if the auxiliary SGPIO register block is present and reports ports, the driver enables AHCI enclosure-management software activity messaging and maps ATA LED messages onto the SGPIO control register.

## Important APIs/Data Structures
- `struct seattle_plat_data`: stores the mapped SGPIO control register.
- `seattle_transmit_led_message()`: translates libata enclosure-management LED state into SGPIO per-port activity/locate/fault bits and updates cached `ahci_em_priv` state.
- `ahci_seattle_get_port_info()`: detects SGPIO availability and chooses between normal AHCI port ops and the Seattle LED-aware port ops.
- `ahci_port_seattle_info`: enables `ATA_FLAG_EM`, `ATA_FLAG_SW_ACTIVITY`, and `ATA_LFLAG_SW_ACTIVITY`.

## Control Flow
Probe gets generic platform resources, enables them, asks `ahci_seattle_get_port_info()` whether SGPIO LED support is available, and activates the host with either the generic or LED-aware `ata_port_info`. `ahci_seattle_get_port_info()` allocates `seattle_plat_data`, maps resource 1, reads the SGPIO feature/port count register, and if ports exist configures enclosure-management fields in `hpriv` before returning the LED-capable port info.

When LED support is active, runtime LED messages flow through `seattle_transmit_led_message()`. It decodes the PMP slot from the `state` bitfield, reads/modifies/writes the SGPIO control register for the relevant port, and updates `pp->em_priv[pmp].led_state` under the port lock.

## Dependencies
- Generic AHCI platform framework.
- libata enclosure-management support through `ATA_FLAG_EM`, `ahci_em_priv`, and `.transmit_led_message`.
- ACPI match table for `AMDI0600`.

## Integration Points
- Reuses the common `struct ahci_host_priv` enclosure-management fields: `em_loc`, `em_buf_sz`, and `em_msg_type`.
- The custom LED path plugs directly into the libata EM messaging interface rather than inventing a private sysfs API.
- Resource 1 is optional in practice; absence simply falls back to standard AHCI behavior.

## Risks
- The driver assumes a fixed SGPIO control bit layout; SoC revisions with different LED wiring would need a different implementation.
- LED state is cached per PMP slot but applied per AHCI port, so PMP/slot semantics need to stay aligned with libata expectations.
- If resource 1 maps but reports zero ports, the driver silently degrades to non-EM behavior.

## Test/Build Signals
- Registration signals are `module_platform_driver(ahci_seattle_driver)` and the ACPI match table.
- PM uses stock platform suspend/resume.
- Runtime signals include the info log `SGPIO LED control is enabled.` and correct activity/locate/fault bit changes when enclosure-management messages are sent.
