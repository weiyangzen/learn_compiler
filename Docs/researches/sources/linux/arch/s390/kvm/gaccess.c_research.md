# Research: sources/linux/arch/s390/kvm/gaccess.c

## Purpose
`gaccess.c` implements guest memory translation and access for s390 KVM. It handles logical-to-absolute translation with DAT and access-register semantics, low-address and storage-key protection, actual data movement into or out of guest memory, atomic cmpxchg on guest addresses, and shadow-page-table fault handling for VSIE/ucontrol cases.

## Important APIs/Data Structures
- Access primitives: `access_guest_with_key()`, `access_guest_abs_with_key()`, `access_guest_real()`, and `cmpxchg_guest_abs_with_key()`.
- Translation/check helpers: `guest_translate_address_with_key()`, `check_gva_range()`, `check_gpa_range()`, `kvm_s390_check_low_addr_prot_real()`.
- IPTE coordination: `ipte_lock()`, `ipte_unlock()`, and `ipte_lock_held()`.
- Shadow-fault handling: `gaccess_shadow_fault()` plus internal walkers such as `walk_guest_tables()` and `_gaccess_do_shadow()`.
- Key internal state includes `struct pgtwalk`, the DAT table-entry unions, and the protection exception encoding helpers around `trans_exc_ending()`.

## Control Flow
- Access begins by converting the guest logical address to effective form, selecting the correct ASCE from PSW/address-space state with `get_vcpu_asce()`, and translating a logical range to per-page GPAs via `guest_range_to_gpas()`.
- `guest_translate_gva()` walks region/segment/page tables directly out of guest memory, validates ASCE/table types, honors EDAT large-page cases, and returns either a GPA or a program interruption code.
- `guest_range_to_gpas()` layers low-address protection and access-key checking on top of translation, emitting correctly encoded program-check metadata into `vcpu->arch.pgm`.
- Data movement then occurs page by page. Fast absolute accesses use `kvm_read_guest_page()` / `kvm_write_guest_page()`, while keyed accesses fault pages in with `kvm_s390_faultin_gfn()` and perform `mvcos` under the requested access key.
- `cmpxchg_guest_abs_with_key()` uses the same fault-in callback model but delegates the actual compare/exchange to size-specific `__cmpxchg_key*` primitives.
- Shadow faults take a different path: `walk_guest_tables()` pins the guest's DAT hierarchy, `_gaccess_shadow_fault()` checks invalidate-sequence races, and `_gaccess_do_shadow()` both protects host mappings and installs the corresponding shadow PTE/CRSTE entries with reverse-mapping metadata.

## Dependencies
- s390 architecture headers for access registers, fault codes, DAT formats, and keyed move/cmpxchg instructions.
- `dat.h`, `gmap.h`, and `faultin.h` for translation structures, shadow-map manipulation, and page fault-in.
- Core KVM guest-memory helpers and memslot queries from `linux/kvm_host.h`.

## Integration Points
- Instruction emulation and intercept handling use these APIs for reading instructions, operands, lowcore fields, and real-space data.
- Shadow-map creation in `gmap.c` depends on the reverse-mapping and shadow-fault logic here.
- Protection and translation exceptions produced here are consumed by program-interruption injection logic in the intercept path.
- IPTE lock helpers coordinate callers that need translation stability while guest DAT tables might otherwise change.

## Risks
- Protection behavior is architecture-heavy: low-address protection, fetch-protection override, storage-protection override, and access-register translation all interact.
- Some write paths can partially modify memory before an error, while others intentionally guarantee nullifying semantics; callers must choose the right API.
- Shadow-fault code is race-prone because it spans pinned guest table pages, `mmu_invalidate_seq`, `mmu_lock`, `children_lock`, and reverse-map updates.
- The keyed access path depends on fault-in callbacks and `mvcos`; a mismatch between translation-time and access-time assumptions can surface as late protection exceptions.

## Test/Build Signals
- Runtime checking is strong: program-check metadata is built explicitly, retry paths use invalidate-sequence barriers, and lock discipline is encoded through `ipte_lock()` and `lockdep`-style assumptions in called helpers.
- Build-time confidence comes from compiling against s390 keyed-move/cmpxchg instructions and the DAT layouts in `dat.h`.
- No file-local tests exist; expected verification comes from instruction emulation, storage-key enforcement, shadow-table invalidation, and cmpxchg behavior under real guests.
