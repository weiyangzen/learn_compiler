# Research: sources/linux/drivers/acpi/acpi_ipmi.c

## Purpose
This file implements the ACPI IPMI OperationRegion handler. It bridges AML IPMI opregion accesses to the kernel IPMI subsystem, tracks available BMC interfaces, serializes request/response exchange, and exposes a helper for other drivers waiting on ACPI IPMI availability.

## Important APIs/Data Structures
`struct acpi_ipmi_device` represents one ACPI-backed IPMI system interface and owns a transmit-message list plus `ipmi_user`. `struct ipmi_driver_data` stores the device list, SMI watcher callbacks, lock, selected SMI, and completion used for first-interface selection. `struct acpi_ipmi_msg` models an in-flight request. Core routines are `ipmi_register_bmc()`, `ipmi_bmc_gone()`, `acpi_ipmi_space_handler()`, `acpi_format_ipmi_request()`, `acpi_format_ipmi_response()`, and exported `acpi_wait_for_acpi_ipmi()`.

## Control Flow
Module init installs the ACPI address-space handler for `ACPI_ADR_SPACE_IPMI` and registers an IPMI SMI watcher. When an eligible ACPI-backed interface appears, `ipmi_register_bmc()` creates an `ipmi_user`, wraps it in `acpi_ipmi_device`, adds it to the driver list, and chooses it as the selected SMI if none was active. AML writes into an IPMI OpRegion arrive in `acpi_ipmi_space_handler()`: the code allocates a message, decodes netfn/cmd from the opregion address, copies the request buffer payload, enqueues the message on the selected device, sends it through `ipmi_request_settime()`, waits for completion, and writes the response/status back into the same ACPI buffer. Incoming asynchronous responses are matched by `msgid` in `ipmi_msg_handler()`.

## Dependencies
The file depends on ACPI address-space registration, the IPMI handler subsystem, completions, krefs, and spinlock-protected in-flight message lists.

## Integration Points
AML accesses are the primary consumer. Other kernel drivers can call `acpi_wait_for_acpi_ipmi()` to block until an ACPI-backed SMI is selected. The IPMI core notifies this driver of interface arrival/removal via `ipmi_smi_watcher`.

## Risks
The selected-SMI model assumes one global interface should service ACPI traffic. A bug in `ipmi_bmc_gone()` removal matching would be high-impact because it mutates the selected interface and flushes message lists. The handler rejects read accesses entirely and only supports the system-interface/BMC channel model, not more complex IPMB routing. Message lifetime correctness relies on krefs plus list removal under locks.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_IPMI` and `IPMI_HANDLER`, producing module `acpi_ipmi`. Runtime checks are successful address-space handler registration, watcher callbacks on BMC appearance, `acpi_wait_for_acpi_ipmi()` completion, correct request/response marshalling, and clean flush/unregister behavior on interface loss or module exit.
