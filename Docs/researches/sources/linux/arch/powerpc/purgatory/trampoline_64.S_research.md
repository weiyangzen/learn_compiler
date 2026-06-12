# Research: sources/linux/arch/powerpc/purgatory/trampoline_64.S

## Purpose
Implements the 64-bit PowerPC kexec purgatory trampoline that preserves a small backup region, patches boot parameters, synchronizes CPUs, and jumps into the next kernel image with the correct endian/MSR state.

## Important APIs/Data Structures
The entry ABI centers on `purgatory_start`, `run_at_load`, and the `slave` slot inside the first 0x100 bytes. Patchable data symbols include `kernel`, `dt_offset`, `backup_start`, `opal_base`, `opal_entry`, `purgatory_sha256_digest`, and `purgatory_sha_regions`. The code also relies on crashdump constants such as `BACKUP_SRC_START` and `BACKUP_SRC_SIZE`.

## Control Flow
Execution branches from `purgatory_start` to `master`. `master` lowers priority, saves CPU ID and physical address, discovers its own runtime address with `bcl/mflr`, optionally copies the backup region, spins briefly so slave threads catch up, loads and patches the device tree and `run_at_load` field, restores OPAL base/entry, and then transfers control to the target kernel. If running little-endian, it clears `MSR_LE` via `srr0/srr1` and enters with `rfid`; otherwise it branches directly through CTR.

## Dependencies
Depends on PowerPC assembly compatibility macros, crashdump constants, and an external setup step that overwrites the first 0x100 bytes and patches the data symbols before execution.

## Integration Points
This is the executable content linked into `purgatory.ro`, then embedded by `kexec-purgatory.S`, and finally patched by the PowerPC kexec loader. The SHA digest/region storage supports purgatory verification flows.

## Risks
The first 0x100 bytes are ABI-defined and overwritten later; changing layout or offsets would break the setup code. Endianness handling, device-tree patch offsets, and backup-region copy logic are all boot-critical and hard to debug once execution leaves the original kernel.

## Test/Build Signals
Build signals are successful assembly and linkage into `purgatory.ro`. Runtime validation is only visible during kexec boot: the next kernel starts with the correct CPU ID/device tree contents and without endian or backup corruption.
