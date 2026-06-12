# Research: sources/linux/drivers/infiniband/hw/hfi1/efivar.h

## Purpose

This header declares the HFI1 EFI variable reader used to retrieve firmware or platform data associated with a specific PCI HFI1 device.

## Important APIs/Data Structures

- `read_hfi1_efi_var(struct hfi1_devdata *dd, const char *kind, unsigned long *size, void **return_data)` is the single exported interface.

## Control Flow

The header has no runtime flow. Callers pass device data and a variable kind; the implementation formats the PCI-specific EFI variable name and returns an allocated buffer on success.

## Dependencies

- Includes `<linux/efi.h>` and `hfi.h` for EFI types and `struct hfi1_devdata`.
- Pairs with `efivar.c`.

## Integration Points

- Used by HFI1 platform-configuration loading code that needs EFI-backed data.
- Shares allocation ownership convention with EPROM platform config readers: caller receives a buffer and size and must free the buffer.

## Risks

- The declaration exposes raw `void **` data ownership; callers must handle size, allocation lifetime, and failure cleanup consistently.
- The header depends on `hfi.h`, so including it pulls in broad HFI1 internal definitions.

## Test/Build Signals

- Build signal is successful compilation of EFI platform configuration callers.
- Runtime signal is successful read of HFI1 EFI variables on systems that provide them.
