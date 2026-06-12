# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_modem_ops.c

## Purpose
This file coordinates modem lifecycle, exception recovery, runtime feature handshakes, reset paths, and initialization/exit of the t7xx modem-facing subsystems. It is the bridge between MHCCIF interrupts, the FSM, CLDMA control paths, port proxy setup, DPMAIF-backed netdev initialization, and PCI reset/PM behavior.

## Important APIs/data structures
Public functions include `t7xx_pci_mhccif_isr`, `t7xx_clear_rgu_irq`, `t7xx_reset_device`, `t7xx_md_exception_handshake`, `t7xx_md_event_notify`, `t7xx_md_reset`, `t7xx_md_init`, and `t7xx_md_exit`. Key data includes `struct t7xx_modem`, `struct t7xx_sys_info`, `struct mtk_runtime_feature`, the local `struct feature_query`, and exception stage enum values from the header.

## Control flow
MHCCIF interrupts are filtered by `t7xx_pci_mhccif_isr`, which records exception/handshake bits under `exp_lock` and notifies the FSM or queues handshake work. `t7xx_md_event_notify` changes MHCCIF masks according to FSM phase and starts async handshake workers. The handshake workers send HS1 feature queries, wait for HS2 events, parse runtime feature data, send HS3 responses, mark core readiness, and wake the FSM. Exception handling steps CLDMA through TX stop/clear, RX stop/clear, and reinitialization while acknowledging MHCCIF exception channels. Initialization allocates modem state, CLDMA controllers, FSM, CCMNI/DPMAIF netdev, port proxy, and starts the FSM.

## Dependencies
This file depends on CLDMA, MHCCIF, PCI, PCIe MAC, register definitions, netdev/CCMNI, port proxy/control message handling, and the FSM state monitor. Optional ACPI reset support changes the reset implementation.

## Integration points
It is called from PCI probe/remove/reprobe paths, MHCCIF IRQ threads, RGU interrupt handling, and FSM routines. Runtime feature parsing invokes `t7xx_port_enum_msg_handler`, which enables WWAN ports. Reset and exception paths coordinate with PCI PM state and CLDMA hardware reset.

## Risks
State-machine ordering is critical: masking/unmasking MHCCIF bits too early can lose handshakes or exceptions. Runtime feature parsing trusts structured lengths and must reject malformed HS2 payloads. Exception recovery sleeps and resets shared queues, so races with open ports or in-flight SKBs can leak or drop data. ACPI and fallback PCI reset behavior differs by build configuration.

## Test/build signals
Signals include successful probe, FSM reaching ready, port enumeration creating expected ports, suspend/resume surviving handshakes, reset sysfs actions returning the device to ready, and exception recovery producing MD_EX events without CLDMA/DPMAIF leaks.
