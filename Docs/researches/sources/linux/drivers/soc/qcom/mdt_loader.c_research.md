# Research: sources/linux/drivers/soc/qcom/mdt_loader.c

## Purpose
This file parses and loads Qualcomm MDT firmware images. It validates ELF32 headers, extracts authentication metadata, computes required memory size, loads split or monolithic firmware segments into caller-provided memory, and optionally initializes Qualcomm SCM PAS authentication state.

## Important APIs/data structures
The exported APIs are `qcom_mdt_get_size()`, `qcom_mdt_read_metadata()`, `qcom_mdt_load_no_init()`, `qcom_mdt_load()`, and `qcom_mdt_pas_load()`. The code uses standard `struct firmware`, `struct elf32_hdr`, `struct elf32_phdr`, Qualcomm MDT flag bits from `qcom_mdt_loader.h`, and `struct qcom_scm_pas_context` for PAS loading.

Internal helpers include `mdt_header_valid()` for ELF/program/section bounds validation, `mdt_phdr_loadable()` for non-hash PT_LOAD segments with memory size, `mdt_load_split_segment()` for `.bNN` files, `__qcom_mdt_pas_init()` for metadata authentication and optional relocation setup, and `qcom_mdt_bins_are_split()` to detect external segment bins.

## Control flow
Metadata reading validates the MDT, finds a hash segment after the first program header, allocates a contiguous header-plus-hash blob, then copies the hash from the current firmware or requests the corresponding split segment. Size calculation scans loadable segments, tracking min physical address and page-aligned max end address.

`qcom_mdt_load_no_init()` validates inputs, detects split bins, finds the minimum physical address, chooses the relocation base from either the minimum MDT address or the allocated physical memory, then copies each loadable segment into the memory region. It rejects segments outside the provided region and segments where `p_filesz > p_memsz`, then zero-fills BSS-style tails.

`qcom_mdt_load()` first calls PAS init without a persistent context, then delegates to `qcom_mdt_load_no_init()`. `qcom_mdt_pas_load()` does the same using an already initialized `qcom_scm_pas_context`.

## Dependencies
The file depends on Linux firmware loading, ELF definitions, overflow-safe size helpers, slab allocation, device logging, and Qualcomm SCM PAS calls: `qcom_scm_pas_init_image()` and `qcom_scm_pas_mem_setup()`.

## Integration points
Remoteproc and other Qualcomm subsystem loaders can use this parser to authenticate and place firmware images. Split firmware naming is derived from the MDT filename by replacing the final three characters with `b%02d`, so callers must pass canonical `.mdt`-style names. PAS context users must initialize the context before `qcom_mdt_pas_load()`.

## Risks
The loader assumes ELF32 MDT layout and rejects unexpected header shapes. Split segment naming depends on filename length and suffix convention. Relocation handling is sensitive to `QCOM_MDT_RELOCATABLE`; a wrong flag changes the segment offset base. The code writes into caller-provided memory and therefore relies on accurate `mem_phys` and `mem_size`. Hash metadata may be embedded or split, so firmware packaging regressions can surface as authentication failures.

## Test/build signals
Build coverage needs the Qualcomm MDT loader and SCM headers. Runtime signals include successful `qcom_mdt_get_size()` on valid MDTs, PAS init success, no "segment outside memory range" or truncation errors during load, correct `reloc_base`, and working split-bin requests for firmware that stores payload in `.bNN` files.
