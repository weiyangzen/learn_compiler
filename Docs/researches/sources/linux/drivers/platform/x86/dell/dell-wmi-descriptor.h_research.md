# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-descriptor.h

## Purpose
This header defines the public interface used by Dell WMI consumers to verify that the descriptor driver has found and validated the Dell WMI descriptor block.

## Important APIs/data structures
The central API is `dell_wmi_get_descriptor_valid()`, whose documented return values distinguish missing descriptor GUID, probe deferral, valid descriptor, and invalid descriptor. The metadata accessors fill caller-provided `u32` pointers for interface version, buffer size, and hotfix.

## Control flow
There is no executable control flow in the header. It establishes the contract that consumers should call `dell_wmi_get_descriptor_valid()` before probing and use the boolean metadata getters only when descriptor data is available.

## Dependencies
It includes `<linux/wmi.h>` for WMI-related types and expects the implementation in `dell-wmi-descriptor.c` to export the declared symbols.

## Integration points
`dell-wmi-base.c` uses this header to defer probing until the descriptor driver has validated firmware state and to choose event parsing behavior from the interface version.

## Risks
The interface is intentionally global rather than per-WMI-device. Consumers relying on the first descriptor entry may not be robust on systems exposing multiple matching descriptors.

## Test/build signals
Compile-time validation is that consumers link against the exported symbols when the descriptor object is built. Runtime validation is consumers seeing `0` from `dell_wmi_get_descriptor_valid()` before using Dell WMI events.
