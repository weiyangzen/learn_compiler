# Research: sources/linux/drivers/usb/gadget/usbstring.c

## Purpose
This file provides small exported helpers for USB gadget string descriptor handling. `usb_gadget_get_string()` converts gadget-driver UTF-8 string tables into USB UTF-16LE string descriptors, and `usb_validate_langid()` validates USB language identifiers before they are used in descriptor logic.

## Important APIs and Data Structures
- `usb_gadget_get_string(const struct usb_gadget_strings *table, int id, u8 *buf)` is exported with `EXPORT_SYMBOL_GPL` for gadget function and composite drivers.
- `usb_validate_langid(u16 langid)` is exported with `EXPORT_SYMBOL_GPL` for language-id validation.
- `struct usb_gadget_strings` supplies the language id and a `struct usb_string` array.
- `struct usb_string` entries are scanned by `id`; the first entry with `s == NULL` ends the table.
- The output buffer is a raw USB string descriptor: `bLength`, `USB_DT_STRING`, then UTF-16LE code units.

## Control Flow
- `usb_gadget_get_string()` handles string id `0` specially by returning a four-byte language-id descriptor from `table->language`.
- For nonzero ids it linearly scans `table->strings` until the requested id is found or the table terminates.
- Unknown ids return `-EINVAL`, causing ep0 descriptor handling to stall.
- Matched UTF-8 strings are length-limited to `USB_MAX_STRING_LEN`, converted with `utf8s_to_utf16s(..., UTF16_LITTLE_ENDIAN, ...)`, and encoded into `buf`.
- Conversion errors are normalized to `-EINVAL`; successful conversion returns the descriptor byte length.
- `usb_validate_langid()` splits a 16-bit LANGID into primary language and sublanguage fields, rejects reserved primary ranges and zero sublanguage, then returns `true`.

## Dependencies
- Uses kernel errno, string, list/device/module headers, and NLS conversion support.
- Depends on USB Chapter 9 definitions in `linux/usb/ch9.h` and gadget data structures in `linux/usb/gadget.h`.
- Relies on `utf8s_to_utf16s()` to implement Unicode conversion rather than open-coding UTF-8 parsing.

## Integration Points
- Gadget UDC and function drivers call `usb_gadget_get_string()` while servicing GET_DESCRIPTOR requests on endpoint zero.
- Composite gadget code can choose a language-specific `usb_gadget_strings` table based on `wIndex`, then call this helper.
- `usb_validate_langid()` can be used by descriptor or OS descriptor paths that accept host-provided or configuration-provided language identifiers.

## Risks
- The caller must provide at least a 256-byte, 16-bit aligned output buffer; this helper does not allocate or validate alignment.
- `strlen()` is applied before UTF-8 conversion, so malformed or embedded-NUL strings are rejected or truncated according to C-string semantics.
- The helper accepts id `0` without validating `table->language`; callers that expose arbitrary LANGIDs should use `usb_validate_langid()`.
- The table scan is linear, which is fine for normal descriptor tables but depends on proper NULL termination.

## Test and Build Signals
- Builds when gadget support includes this object through the surrounding USB gadget make rules.
- Compile signals include successful resolution of `utf8s_to_utf16s`, `USB_MAX_STRING_LEN`, `USB_DT_STRING`, and gadget string structures.
- Runtime signals are correct descriptor lengths for id `0`, expected stalls for unknown ids, and successful enumeration with UTF-8 manufacturer/product/serial strings.
- Edge tests should cover invalid UTF-8, maximum-length strings, reserved LANGIDs, zero sublanguage LANGIDs, and ordinary US-ASCII strings.
