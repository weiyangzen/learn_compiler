# Research: sources/linux/drivers/input/misc/pcap_keys.c

## Purpose
This file implements input handling for Motorola PCAP2 events: the power key and headphone button. It maps PCAP IRQs to `KEY_POWER` and `KEY_HP` input events.

## Important APIs/Data Structures
`struct pcap_keys` stores the parent `struct pcap_chip` and input device. `pcap_keys_handler()` converts the Linux IRQ back to a PCAP IRQ number, reads `PCAP_REG_PSTAT`, and reports the inverted status bit for supported IRQs.

## Control Flow
`pcap_keys_probe()` allocates private and input objects manually, obtains the parent PCAP chip, sets EV_KEY capabilities for `KEY_POWER` and `KEY_HP`, registers input, requests the ONOFF IRQ, then requests the MIC IRQ. If the second IRQ request fails, it frees the first and unregisters input. Remove frees both IRQs, unregisters input, and frees private memory.

## Dependencies
The driver depends on the EZX PCAP MFD API, platform bus, standard IRQ request/free APIs, input core, and manual heap allocation. It registers as platform driver `pcap-keys` and has alias `pcap_keys`.

## Integration Points
The parent PCAP driver supplies IRQ mapping via `pcap_to_irq()` and `irq_to_pcap()` and register access through `ezx_pcap_read()`. User space receives a BUS_HOST input device named after the platform device.

## Risks
The IRQ handler does not check the return value from `ezx_pcap_read()`. Status bits are inverted before reporting, so integration depends on PCAP active-low semantics. The driver uses manual allocation and non-devm IRQs, increasing cleanup-path sensitivity.

## Test/Build Signals
Build hooks are `module_platform_driver(pcap_keys_device_driver)` and `MODULE_ALIAS("platform:pcap_keys")`. Testing should cover both IRQs, status inversion, second IRQ request failure, parent IRQ mapping, input registration failure, and remove cleanup.
