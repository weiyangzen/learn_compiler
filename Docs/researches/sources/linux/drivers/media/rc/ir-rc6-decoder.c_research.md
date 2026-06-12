# Research: sources/linux/drivers/media/rc/ir-rc6-decoder.c

## Purpose
This file implements software decode/encode for RC6 mode 0 and RC6-6A variants, including MCE, 20-, 24-, and 32-bit forms.

## Important APIs/Data Structures
The handler is `rc6_handler`. Important functions are `rc6_mode()`, `ir_rc6_decode()`, and `ir_rc6_encode()`. State lives in `dev->raw->rc6`, including header, toggle, body, count, and wanted bit count. Constants define RC6 prefix, toggle, body, suffix, and MCE customer codes.

## Control Flow
Decode recognizes prefix pulse/space, reads four header bits, reads the double-length toggle bit, determines mode, then consumes body bits until the expected bit count or RC6-6A suffix space. Completion maps mode 0 to `RC_PROTO_RC6_0`, maps RC6-6A length/customer code to the proper protocol, strips MCE toggle where needed, and emits `rc_keydown()`. Encoding emits header, toggle, and data Manchester segments for supported variants.

## Dependencies
It depends on `rc-core-priv.h`, Manchester raw generation, timing helpers, and rc-core protocol masks/constants.

## Integration Points
Raw devices use this handler for RC6-family decoding. The iMON driver can configure hardware for RC6 MCE scancodes separately, while raw receivers use this generic decoder.

## Risks
RC6-6A permits variable length up to 128 bits but this implementation stores only what fits in `body` and supports selected lengths. MCE/Zotac/Kathrein customer-code classification changes toggle handling and scancode masking.

## Test/Build Signals
Validation should cover RC6_0, RC6_6A_20, RC6_6A_24, generic RC6_6A_32, RC6_MCE customer codes, toggle extraction, too-long body rejection, and encode buffer limits.
