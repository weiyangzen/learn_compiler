# Research: sources/linux/tools/lib/bpf/libbpf_legacy.h

## Purpose
`libbpf_legacy.h` preserves deprecated or discouraged libbpf APIs so older or libbpf-1.0-transition applications continue to build. It separates compatibility declarations from the preferred modern public API.

## Important APIs/Data Structures
- enum `libbpf_strict_mode` defines legacy strict-mode feature bits such as `LIBBPF_STRICT_ALL`, clean pointers, direct errors, strict section names, no global object list, automatic memlock rlimit behavior, and legacy map-definition rejection.
- `libbpf_set_strict_mode` remains declared but is documented as no-op for libbpf 1.0+.
- `libbpf_get_error` extracts legacy pointer-encoded errors or returns `-errno` for NULL under modern behavior.
- `DECLARE_LIBBPF_OPTS` aliases `LIBBPF_OPTS`.
- Discouraged aliases include `libbpf_find_kernel_btf`, `bpf_program__get_type`, `bpf_program__get_expected_attach_type`, `bpf_map__get_pin_path`, `btf__get_raw_data`, and `btf_ext__get_raw_data`.

## Control Flow
The header contributes declarations only. Callers that still include or call legacy APIs can compile, while implementations preserve compatibility or forward to modern names. The strict-mode enum records historical behavior toggles, but the comments indicate those toggles no longer change libbpf 1.0+ behavior.

## Dependencies
It includes `<linux/bpf.h>`, standard boolean/size/integer headers, and `libbpf_common.h`. It forward declares `struct bpf_program`, `struct bpf_map`, `struct btf`, and `struct btf_ext`.

## Integration Points
`libbpf.h` includes this header, so legacy declarations remain visible from the main public header. Implementation files elsewhere must provide the declared symbols or aliases. Application migration tooling can use this header as a boundary between preferred and discouraged APIs.

## Risks
Legacy APIs can mislead new callers into relying on obsolete error conventions or strict-mode settings. `libbpf_get_error` is especially fragile because errno can change between the failing call and the check. Removing or changing these declarations would be an ABI/API break for older applications. Keeping discouraged names visible also increases documentation burden.

## Test/Build Signals
Build signals include compiling older sample code that uses `DECLARE_LIBBPF_OPTS`, `libbpf_get_error`, and discouraged accessors. Runtime signals should confirm legacy wrappers return values compatible with modern equivalents. Warning/deprecation tests can check that discouraged interfaces remain available but are clearly separated from preferred APIs.
