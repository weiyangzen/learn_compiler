# Research: sources/linux/drivers/accel/habanalabs/include/hw_ip/pci/pci_general.h

## Purpose
Defines common PCI ELBI configuration-space register offsets and a small revision-ID enum used by HabanaLabs PCI support code.

## Important APIs/Data Structures
- ELBI register offsets: `mmPCI_CONFIG_ELBI_ADDR`, `mmPCI_CONFIG_ELBI_DATA`, `mmPCI_CONFIG_ELBI_CTRL`, `mmPCI_CONFIG_ELBI_STS`.
- Status and control bits: `PCI_CONFIG_ELBI_CTRL_WRITE`, `PCI_CONFIG_ELBI_STS_ERR`, `PCI_CONFIG_ELBI_STS_DONE`, and `PCI_CONFIG_ELBI_STS_MASK`.
- `enum hl_revision_id` names hardware revisions `A` through `D` plus `REV_ID_INVALID`.

## Control Flow
There is no runtime logic here. PCI helper code typically:
1. Writes a target address to `mmPCI_CONFIG_ELBI_ADDR`.
2. Writes or reads `mmPCI_CONFIG_ELBI_DATA`.
3. Uses `mmPCI_CONFIG_ELBI_CTRL` to trigger writes.
4. Polls `mmPCI_CONFIG_ELBI_STS` for `DONE` or `ERR`.

## Dependencies
- No includes beyond the header guard.
- Depends on PCI access routines elsewhere to implement the actual transaction protocol.

## Integration Points
- Generic PCI register access helpers can use these offsets for indirect ELBI operations.
- Revision handling code can translate raw PCI revision IDs into `enum hl_revision_id`.

## Risks
- The `WRITE`, `DONE`, and `ERR` bits imply a specific ordering protocol; misuse can corrupt indirect PCI accesses.
- The revision enum is intentionally small and may not cover newer revisions without extension.

## Test/Build Signals
- Build signal is successful compilation of PCI helpers that include these definitions.
- Runtime confidence comes from reliable ELBI reads/writes and correct revision decoding during probe.
