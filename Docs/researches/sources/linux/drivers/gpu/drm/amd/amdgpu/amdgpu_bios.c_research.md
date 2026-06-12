# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_bios.c

## Purpose
This file locates, reads, validates, and releases AMDGPU VBIOS images. It supports multiple BIOS sources including PCI ROM BAR, VRAM BAR, platform ROM resources, ACPI ATRM, ACPI VFCT, ASIC-specific ROM reads, disabled ROM BAR reads, and SR-IOV dynamic critical-region data.

## Important APIs/Data Structures
- Public APIs are `amdgpu_get_bios()`, `amdgpu_read_bios()`, `amdgpu_bios_release()`, and `amdgpu_soc15_read_bios_from_rom()`.
- Static read paths include `amdgpu_read_bios_from_vram()`, `amdgpu_read_bios_from_rom()`, `amdgpu_read_platform_bios()`, `amdgpu_atrm_get_bios()`, `amdgpu_acpi_vfct_bios()`, `amdgpu_read_disabled_bios()`, `amdgpu_get_bios_apu()`, and `amdgpu_get_bios_dgpu()`.
- Validation constants check the 0x55/0xaa ROM signature, AMD VBIOS signature string at offset 0x30, ROM length from byte 2, and ATOM/MOTA marker in the BIOS header.
- ACPI-specific paths use ATRM 4 KiB block reads and VFCT GOP VBIOS image headers.

## Control Flow
- Every successful source fills `adev->bios` and `adev->bios_size`, then calls `check_atom_bios()` before returning true. Failed validation releases the allocated BIOS buffer.
- `amdgpu_get_bios()` chooses APU or dGPU source ordering, then sets `adev->is_atom_fw` for Vega10 and newer ASICs.
- APU order is VFCT, VRAM BAR, PCI ROM BAR, platform ROM.
- dGPU order is ATRM, VFCT, VRAM BAR, ROM/platform order depending on shadow ROM preference, ASIC ROM read, then disabled ROM BAR.
- VRAM BAR reads handle APU/discrete posting constraints, absent BARs, and SR-IOV dynamic critical-region lookup.
- SOC15 ROM reading programs ROM index/data registers through SMUIO/NBIO offsets and streams dwords into the caller-provided buffer.

## Dependencies
- Uses PCI ROM mapping, PCI resources, platform ROM resource fields, ACPI table/method APIs, ioremap/memcpy_fromio, AMDGPU ASIC function hooks, SR-IOV virtualization helpers, SMUIO/NBIO register offsets, and ATOM table definitions.
- `amdgpu_get_bios()` feeds `amdgpu_atombios_init()` and atomfirmware/legacy parser selection through `adev->bios` and `adev->is_atom_fw`.

## Integration Points
- Device initialization depends on this file to produce a valid ATOM/atomfirmware BIOS image before display, clock, memory, and firmware table parsing.
- Dual-GPU laptop support integrates with ACPI ATRM/VFCT paths.
- SR-IOV VFs can obtain VBIOS from VRAM or dynamic virtualization data rather than physical ROM BARs.
- SOC15 ASIC-specific read hooks can point to `amdgpu_soc15_read_bios_from_rom()`.

## Risks
- Source ordering is platform-sensitive; changing fallback order can regress APUs, dGPUs, shadow ROM systems, or dual-GPU laptops.
- ACPI VFCT and ATRM parsing must bound table offsets and block copies; malformed firmware can otherwise expose broken BIOS data.
- `amdgpu_atrm_get_bios()` allocates a fixed 256 KiB buffer and validates the whole size even if ATRM returned less than a full image.
- `amdgpu_soc15_read_bios_from_rom()` writes dword data into the caller buffer after only length and pointer validation; callers must size buffers correctly.
- `adev->is_atom_fw` is inferred from ASIC generation after a BIOS is found, so future generation boundaries must remain aligned with parser support.

## Test/Build Signals
- Build with and without `CONFIG_ACPI` to cover ATRM/VFCT stubs and real implementations.
- Runtime logs should identify the selected VBIOS source: VFCT, VRAM BAR, ROM BAR, platform, ATRM, ROM, or disabled ROM BAR.
- Validation should cover APU boot with external primary GPU, dGPU shadow ROM resources, SR-IOV VF dynamic critical region, invalid signature rejection, and SOC15 ROM register reads.
