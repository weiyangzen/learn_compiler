# Research: sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFDebugAddr.cpp

Source group: `group-006322-b0d3227dbd7e`
Grouped report: `Docs/researches/groups/group-006322-b0d3227dbd7e_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFDebugAddr.cpp`

- Purpose: parses and dumps `.debug_addr` tables for DWARF v5 and older split-DWARF-style monolithic tables.
- Important symbols:
  - `extractAddresses()` validates address-size support, table byte multiple, and fills `Addrs` via relocation-aware reads.
  - `extractV5()` parses length/version/addr-size/seg-size header and warns on CU/table address-size mismatch.
  - `extractPreStandard()` treats the remainder of the section as a raw table for pre-v5 CUs.
  - `extract()` dispatches based on CU version.
  - `getAddrEntry()` bounds-checks indexed lookup; `getFullLength()` returns total serialized bytes when length exists.
- Dependencies/configuration:
  - Uses `DWARFDataExtractor`, `DWARFContext::checkAddressSizeSupported`, `DIDumpOptions`, and DWARF format helpers.
  - Segment selector size other than zero is explicitly unsupported.
- Integration role:
  - Consumed by context dump code and any DWARF v5 address-pool consumers.
- Risks:
  - Pre-standard mode interprets the rest of the section with no internal boundaries.
  - Version `0` is treated as suspicious but assumed to mean v5.
  - `dump()` only supports address sizes 2/4/8.
- Study notes:
  - The main distinction is “headered v5 contribution” vs “raw address pool”.
  - Warning callback usage matters: some mismatches are not fatal.
