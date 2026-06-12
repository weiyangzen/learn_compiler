# Research: sources/linux/arch/s390/kvm/diag.c

## Purpose
`diag.c` handles selected s390 `DIAG` intercepts in-kernel. It decodes the diagnose subcode, validates guest state, performs the requested KVM-side action when supported, and otherwise returns `-EOPNOTSUPP` so userspace or generic intercept handling can take over.

## Important APIs/Data Structures
- `kvm_s390_handle_diag()` is the top-level dispatcher for diagnose codes.
- `diag_release_pages()` and `do_discard_gfn_range()` implement `DIAG 0x10` page-discard behavior against memslots and prefix-swapped lowcore pages.
- `__diag_page_ref_service()` implements `DIAG 0x258` page-reference-service token setup/cancel using the in-memory parameter block read through `read_guest_real()`.
- `__diag_time_slice_end()` and `__diag_time_slice_end_directed()` implement `DIAG 0x44` and `0x9c` guest yield behavior.
- `__diag_ipl_functions()` maps `DIAG 0x308` reset subcodes to `KVM_EXIT_S390_RESET`.
- `__diag_virtio_hypercall()` maps `DIAG 0x500` to the virtio-ccw notification bus.

## Control Flow
- `kvm_s390_handle_diag()` first rejects problem-state execution with a privileged-operation interruption, then decodes the base/disp field as the diagnose code.
- `DIAG 0x10` reads guest register arguments, validates page alignment and range semantics, then discards memslot-backed pages. If the range overlaps the guest prefix area, it splits the discard into before-prefix, prefix, and after-prefix segments.
- `DIAG 0x258` reads and validates a guest parameter block, then either installs pfault token state or cancels it. The function follows architecture-specific return-code rules instead of simply failing repeated setup/cancel operations.
- `DIAG 0x44` marks spin/yield behavior via `kvm_vcpu_on_spin()`. `DIAG 0x9c` attempts directed yield to a target VCPU and rate-limits host-side yield forwarding with `forward_cnt` and `cur_slice`.
- `DIAG 0x308` records reset flags in `vcpu->run`, may stop the VCPU for non-protected-virtualization cases, and exits to userspace with `-EREMOTE`.
- `DIAG 0x500` only succeeds for css-supported virtio-ccw notify requests, forwarding register payloads to `kvm_io_bus_write_cookie()`.

## Dependencies
- KVM memslot iteration and guest register access from core KVM headers.
- s390 helpers for prefix handling, program-interruption injection, and trace/events.
- `gaccess.h` for guest memory reads and `gmap.h` / `asm/gmap_helpers.h` for discard operations.
- Virtio-ccw support through `asm/virtio-ccw.h`.

## Integration Points
- Intercept dispatch in `intercept.c` reaches this file for opcode `0x83`.
- Page-reference service state written here feeds asynchronous page-fault behavior stored in `vcpu->arch`.
- Reset and virtio hypercall paths communicate directly with userspace-visible `run` state and KVM I/O bus infrastructure.
- Discard handling operates against the guest address map represented by KVM memslots and lowcore prefix translation.

## Risks
- The prefix-overlap slow path is easy to get wrong because guest page `0`/`1` may be remapped through the current prefix area.
- `DIAG 0x9c` uses static forwarding counters, so behavior depends on global host timing rather than per-VM state.
- `DIAG 0x258` must follow architecture-specific return conventions precisely; changing those semantics would break guest pfault handshakes.
- Hypercall handling is intentionally narrow; unsupported diagnose values fall back out of the kernel path.

## Test/Build Signals
- The file has clear runtime instrumentation through `VCPU_EVENT`, `trace_kvm_s390_*`, and per-instruction statistics counters.
- Build correctness depends on diagnose opcode dispatch matching the intercept layer and on virtio-ccw support being compiled when referenced.
- No dedicated tests appear here; expected validation comes from guest diagnose instruction behavior, pfault setup/cancel flows, reset exits, and virtio-ccw notification handling.
