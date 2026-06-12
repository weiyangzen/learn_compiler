# Research: sources/linux/drivers/edac/mce_amd.c

## Purpose
`mce_amd.c` is the generic in-kernel AMD/Hygon machine-check decoder used by EDAC. It does not own a memory controller directly; instead it interprets MCA bank status for many AMD families, prints human-readable diagnostics, and optionally delegates DRAM-ECC-specific decoding to another EDAC component through a registered callback.

## Important APIs/data structures
- `struct amd_decoder_ops fam_ops`: per-family function table for MC0/MC1/MC2 decode helpers on pre-SMCA systems.
- `decode_dram_ecc`: optional callback registered by another driver through `amd_register_ecc_decoder()`.
- Family-specific decode helpers such as `k8_mc0_mce()`, `f15h_mc1_mce()`, and `f16h_mc2_mce()`.
- `decode_mc0_mce()` through `decode_mc6_mce()`: per-bank pretty-printers for classic MCA layouts.
- `decode_smca_error()`: Scalable MCA path keyed by `smca_get_bank_type()`.
- `amd_decode_mce()`: main MCE notifier callback registered on the decode chain.

## Control flow
The file initializes early with `early_initcall(mce_amd_init)`. Init first verifies the boot CPU vendor is AMD or Hygon, refuses to load under a hypervisor, and then either selects the SMCA path or installs a family-specific decode table into `fam_ops` based on `boot_cpu_data.x86`.

At runtime `amd_decode_mce()` is invoked from the x86 MCE decode chain. It skips events already consumed by corrected-error collectors, prints a high-level severity string from `decode_error_status()`, dumps the core `MCi_STATUS` flags, address, PPIN, syndrome, and IPID, and then dispatches into one of two decode families.

For SMCA systems, `decode_smca_error()` maps the bank number to a bank type, prints a long-form block name, and calls the optional DRAM-ECC callback for UMC banks with `xec == 0`. For pre-SMCA systems, the driver switches on `m->bank` and calls the corresponding `decode_mc*` function, which further consults the per-family decode table in `fam_ops`.

Regardless of family, the notifier also prints a generic decoded error-code summary via `amd_decode_err_code()` and marks the MCE as handled by EDAC. When built as a module, unload simply unregisters the decode notifier.

## Dependencies
- x86 MCE notifier-chain infrastructure.
- AMD/Hygon CPU-family detection and SMCA helper APIs such as `smca_get_bank_type()`.
- Optional downstream DRAM ECC decoder via `amd_register_ecc_decoder()` / `amd_unregister_ecc_decoder()`.
- `mce_amd.h` macros for extracting MCA fields and shared string tables.

## Integration points
- Registers on the global MCE decode chain with `MCE_PRIO_EDAC`.
- Exports `amd_register_ecc_decoder()` and `amd_unregister_ecc_decoder()` so a memory-controller-specific EDAC driver can add deeper DRAM address/syndrome decoding.
- Interacts with corrected-error handling by respecting and setting `MCE_HANDLED_CEC` / `MCE_HANDLED_EDAC`.

## Risks
- Decoding tables are highly family- and bank-specific; unsupported or newly introduced families can fall into generic warnings or misleading outputs.
- The file mixes printk-oriented textual decoding with callback-based DRAM ECC delegation, so consumers must understand that some structured detail is emitted only out-of-band through the callback.
- Several decode paths assume particular bit semantics for legacy families and banks; silicon quirks or spec drift can easily make messages inaccurate without failing obviously.

## Test/build signals
- Build signals: x86 MCE support is mandatory; module unload support exists only under `#ifdef MODULE`.
- Runtime signals: main output is kernel log text rather than sysfs state; successful init prints `"MCE: In-kernel MCE decoding enabled."`
- Regression tests should cover SMCA versus legacy families, UMC callback delegation, already-handled MCE suppression, and per-bank decoding for representative families 0xf, 0x15, and 0x17+.
