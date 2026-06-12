# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-mci.c

## Purpose
`ddbridge-mci.c` implements the DDBridge microcode interface used by firmware-driven MAX cards such as SX8. It provides serialized command submission, reset/configuration, interrupt completion, shared base lifetime, and frontend allocation glue.

## Important APIs/Data Structures
The exported APIs are `ddb_mci_cmd`, `ddb_mci_config`, and `ddb_mci_attach`. Runtime objects are `struct mci_base` for shared link or port state and `struct mci` for each frontend. A global `mci_list` lets multiple frontend instances share one base keyed by link or port depending on config type.

## Control Flow
`ddb_mci_attach` allocates frontend state, finds or creates a shared base, registers an IRQ callback, resets and probes the MCI block, optionally calls config-specific base init, copies DVB frontend ops from `struct mci_cfg`, initializes demod/tuner numbering, and returns the embedded frontend. `ddb_mci_cmd` locks `mci_lock`, writes a command block to `MCI_COMMAND`, starts hardware with done interrupt enabled, waits up to one second, and reads `MCI_RESULT`. `ddb_mci_config` writes SX8 TS configuration for device ID `0x0009`.

## Dependencies
It depends on DDBridge MMIO helpers, MCI register/command definitions from `ddbridge-mci.h`, completions, mutexes, and core interrupt registration via `ddb_irq_set`.

## Integration Points
`ddbridge-max.c` calls `ddb_mci_attach` for MCI frontends. `ddbridge-sx8.c` supplies the `mci_cfg` and calls `ddb_mci_cmd`/`ddb_mci_config` for tuning and IQ mode. Core IRQ handling invokes the registered MCI completion handler.

## Risks
Shared-base lifetime is reference-counted in frontend release code outside this file's attach path; mismatches can leak or free shared state while commands are active. Command/result lengths are whole-struct transfers, so command layout compatibility with firmware is critical. The global list is not explicitly protected by a lock in this file. Timeouts return `-EIO` but leave hardware recovery to callers.

## Test/Build Signals
Build validates MCI layout and exported symbols. Runtime signals are successful MCI reset to `MCI_CONTROL_READY`, no `MCI timeout` warnings during status/tune calls, and correct shared-base reuse across multiple frontend instances.
