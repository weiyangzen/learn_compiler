# Research: sources/linux/drivers/net/ethernet/brocade/bna/cna_fwimg.c

## Purpose
`cna_fwimg.c` loads and exposes firmware images for CT and CT2 CNA devices. It provides cached firmware buffers to probe-time driver initialization and chunk/size callbacks used by lower BFA firmware-loading code.

## Important APIs/Data Structures
- Global firmware owner: `const struct firmware *bfi_fw`, released at module exit in `bnad.c`.
- Cached image pointers and sizes: `bfi_image_ct_cna`, `bfi_image_ct2_cna`, `bfi_image_ct_cna_size`, and `bfi_image_ct2_cna_size`.
- Internal loader: `cna_read_firmware(struct pci_dev *pdev, u32 **bfi_image, u32 *bfi_image_size, char *fw_name)`.
- Public selector: `cna_get_firmware_buf(struct pci_dev *pdev)`.
- BFA callbacks: `bfa_cb_image_get_chunk(enum bfi_asic_gen asic_gen, u32 off)` and `bfa_cb_image_get_size(enum bfi_asic_gen asic_gen)`.

## Control Flow
- `cna_get_firmware_buf` selects CT2 firmware for `BFA_PCI_DEVICE_ID_CT2`; otherwise it uses CT firmware for devices matching `bfa_asic_id_ct`.
- Firmware is loaded lazily once per ASIC family. If the cached size is zero, `cna_read_firmware` calls `request_firmware`, stores the firmware data pointer as a `u32 *`, records size in 32-bit words, assigns global `bfi_fw`, and converts each little-endian word to CPU order in place.
- `bfa_cb_image_get_chunk` returns the cached image pointer plus an offset for CT or CT2.
- `bfa_cb_image_get_size` returns the cached image size for CT or CT2.

## Dependencies
- Includes Linux firmware support, `bnad.h`, `bfi.h`, and `cna.h`.
- Uses PCI device IDs and ASIC generation helpers from the BFI/BFA headers.
- Firmware names are `CNA_FW_FILE_CT` and `CNA_FW_FILE_CT2` from `cna.h`.

## Integration Points
- `bnad_pci_probe` calls `cna_get_firmware_buf` under `bnad_fwimg_mutex` before PCI/netdev setup proceeds.
- `bnad_module_exit` releases `bfi_fw`.
- Lower firmware-loading code calls `bfa_cb_image_get_chunk` and `bfa_cb_image_get_size` by ASIC generation.

## Risks
- Only one global `bfi_fw` is retained. If both CT and CT2 images are loaded, the last loaded firmware pointer is the one released at module exit, so the other firmware object lifetime is unclear from this file.
- The code casts firmware data to `u32 *` and converts words in place. This assumes firmware storage is writable/aligned and size is a multiple of four bytes.
- Cached image pointers are not reference-counted per device; unload/reload and multiple-device lifetime depends on module-level lifetime.
- Offset bounds are not checked in `bfa_cb_image_get_chunk`; callers must ensure `off < size`.

## Test/Build Signals
- Build should verify BFI ASIC generation and PCI ID symbols are visible.
- Runtime probe tests should cover CT firmware load, CT2 firmware load, missing firmware failure, multiple adapters of the same ASIC, and mixed CT/CT2 adapters.
- Firmware-load tests should validate image size, endian conversion expectations, and absence of use-after-release on module exit.
