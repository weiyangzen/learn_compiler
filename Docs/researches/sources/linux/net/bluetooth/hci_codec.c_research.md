# Research: sources/linux/net/bluetooth/hci_codec.c

## Purpose
`hci_codec.c` reads local Bluetooth controller codec support and codec capabilities through synchronous HCI commands, then stores the results in the HCI device's local codec list.

## Important APIs/data structures
Public functions are `hci_read_supported_codecs()`, `hci_read_supported_codecs_v2()`, and `hci_codec_list_clear()`. Important data structures include `struct codec_list`, `struct hci_op_read_local_codec_caps`, `struct hci_rp_read_local_codec_caps`, standard and vendor codec response structs, and `hdev->local_codecs`.

## Control flow
`hci_read_supported_codecs()` sends the legacy Read Local Supported Codecs command, validates response sizes, enumerates standard codecs and vendor codecs, then asks `hci_read_codec_capabilities()` to read ACL/SCO capabilities for each. The v2 function performs the same pattern with transport masks supplied per codec. Capability reading iterates each transport bit, falls back to adding a codec with no capabilities if the controller lacks the command, otherwise sends Read Local Codec Capabilities, validates nested capability lengths, and appends a `codec_list` entry under the HCI device lock. `hci_codec_list_clear()` deletes and frees list entries.

## Dependencies
It depends on Bluetooth HCI core command helpers, HCI command/response struct definitions, list management, allocation, skb parsing, and HCI device locking.

## Integration points
HCI initialization paths outside this subset call the read functions to populate `hdev->local_codecs`. Other audio or management code can inspect the resulting codec list. `hci_codec.h` declares the functions, and the Bluetooth Makefile links this file into the core object.

## Risks
The code parses variable-length controller responses, so all flex-array and nested length checks are critical. In `hci_read_codec_capabilities()`, the code jumps to `error` for malformed capability responses but still frees the skb, which is appropriate; however, failed reads skip entries entirely. The command support check uses a specific bit in `hdev->commands[45]`, which must match the HCI feature table.

## Test/build signals
Runtime signals include no parse errors on controllers with legacy or v2 codec responses, populated `hdev->local_codecs`, correct vendor codec cid/vid storage, and clean list freeing during HCI device teardown.
