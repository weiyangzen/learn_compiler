# Research: sources/linux/net/wireless/radiotap.c

## Purpose

This file implements the exported radiotap parser iterator used to walk fields in an IEEE 802.11 radiotap header. It validates header bounds, handles extended present bitmaps, accounts for per-field alignment and size, and supports registered vendor namespaces.

## Important APIs/Data Structures

- `ieee80211_radiotap_iterator_init()` initializes a `struct ieee80211_radiotap_iterator` over a supplied radiotap header and packet length.
- `ieee80211_radiotap_iterator_next()` advances the iterator to the next present argument and exposes `this_arg_index`, `this_arg`, and `this_arg_size`.
- `rtap_namespace_sizes[]` maps standard radiotap field indices to required alignment and size.
- `radiotap_ns` is the built-in standard radiotap namespace.
- `find_ns()` selects a vendor namespace by OUI and sub-namespace from `struct ieee80211_radiotap_vendor_namespaces`.

## Control Flow

Initialization first verifies that the buffer can contain a radiotap header, supports only radiotap version 0, and checks that `it_len` fits within the caller-supplied maximum length. It initializes iterator private fields from the base present bitmap and positions `_arg` after the fixed header. If the first present bitmap has the extension bit set, it scans successive bitmap words until the extension chain ends, checking each step against the stated radiotap length. The iterator is then ready to return field payloads.

`ieee80211_radiotap_iterator_next()` loops over bitmap bits. If a field is absent, it advances to the next entry. If present, it determines alignment and size from the current namespace. Unknown fields in the standard namespace end iteration; unknown fields in vendor namespaces skip to the next namespace data block and abandon that namespace. Before returning a field, the function aligns `_arg` relative to the start of the radiotap header, handles vendor namespace metadata and length, stores public result fields, advances `_arg`, and rejects reads beyond `_max_length`.

Special radiotap bits update namespace state: vendor namespace fields select or expose vendor data, radiotap namespace fields return to the standard namespace, and extension bits load the next bitmap word and optionally reset the namespace-local index.

## Dependencies

- Includes `<net/cfg80211.h>` and `<net/ieee80211_radiotap.h>` for iterator, namespace, and field definitions.
- Includes `<linux/unaligned.h>` and uses `get_unaligned_le16()` / `get_unaligned_le32()` because radiotap fields are not naturally aligned.
- Uses kernel export macros; both public iterator functions are exported.

## Integration Points

- Used by monitor-mode, packet injection, capture, or driver code that needs to parse radiotap metadata from frames.
- The iterator API is declared in cfg80211 headers and exported for other kernel modules.
- Vendor namespace parsing integrates with caller-supplied namespace tables, allowing drivers or subsystems to parse private radiotap extensions while retaining safe skipping for unknown vendor data.

## Risks

- The iterator performs pointer arithmetic against `_rtheader` and `_max_length`; any future changes must preserve overflow and bounds checks.
- Callers must use unaligned access helpers when reading `this_arg`, as the iterator only positions pointers and does not copy aligned values.
- `this_arg` may be modified by callers for compound arguments; caller misuse can make subsequent local parsing confusing even though iterator internals are advanced before return.
- Standard namespace size information is incomplete by design; adding new radiotap fields requires updating `rtap_namespace_sizes[]` or the iterator may stop before newer fields.
- Vendor namespace length handling must remain strict because malformed headers can otherwise skip beyond the radiotap section.

## Test/Build Signals

- Build coverage confirms radiotap enum values and iterator struct fields match headers.
- Parser tests should include minimal headers, invalid versions, short buffers, mismatched `it_len`, long extension bitmap chains, standard fields requiring padding, unknown standard fields, known and unknown vendor namespaces, and truncated vendor payloads.
- Runtime validation can compare parsed field order and offsets against known radiotap header byte strings.
- Kernel warning-free operation under fuzzed radiotap input is an important safety signal.
