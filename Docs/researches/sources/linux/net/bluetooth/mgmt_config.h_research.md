# Research: sources/linux/net/bluetooth/mgmt_config.h

## Purpose
`mgmt_config.h` declares the management configuration command handlers implemented in `mgmt_config.c`.

## Important APIs/Data Structures
- `read_def_system_config()` and `set_def_system_config()` handle persistent/default system configuration.
- `read_def_runtime_config()` and `set_def_runtime_config()` handle runtime configuration, although the current implementation is mostly stubbed.
- The API shape follows the mgmt handler convention: `struct sock *sk`, `struct hci_dev *hdev`, an opaque request buffer, and request length.

## Control Flow
This header has no executable control flow. It allows the mgmt dispatcher to call the four handlers when the corresponding mgmt opcodes are received.

## Dependencies
The prototypes require declarations for `struct sock`, `struct hci_dev`, and integer types such as `u16`. Those are expected to be present through the including translation unit's Bluetooth/kernel headers; this header does not include them itself.

## Integration Points
The file integrates `mgmt_config.c` with the broader management command implementation. It is included by `mgmt_config.c` and likely by the mgmt opcode dispatch code.

## Risks
Because the header has no include guard or explicit includes in this snapshot, it relies on include order. That is common in some kernel-internal headers but fragile if reused elsewhere. Prototype drift between this header and `mgmt_config.c` would break the mgmt dispatcher build.

## Test/Build Signals
A full Bluetooth build with management enabled is the main signal. Static analysis can flag missing declarations if the header is included from a different order than expected.
