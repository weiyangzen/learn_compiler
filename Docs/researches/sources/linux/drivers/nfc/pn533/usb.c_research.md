# Research: sources/linux/drivers/nfc/pn533/usb.c

## Purpose
Implements the USB transport for PN533-compatible NFC readers, including standard PN533 USB devices, SCM SCL3711, Sony PaSoRi, and ACS ACR122U CCID-like devices. It manages USB bulk URBs, ACK/response sequencing, aborts, ACR122 frame wrapping, and common PN533 core registration.

## Important APIs/data structures
`struct pn533_usb_phy` stores USB device/interface, IN/OUT/ACK URBs, ACK buffer, and common PN533 pointer. `usb_phy_ops` supplies send frame, send ACK, and abort. ACR122-specific structs model CCID headers, APDU headers, TX/RX frames, and reader power-on response state. `pn533_acr122_frame_ops` customizes frame construction/validation for CCID encapsulation.

## Control flow
Probe allocates PHY, IN buffer, URBs, discovers bulk endpoints, fills URBs, selects protocol masks/device type from USB ID, powers on ACR122 readers when needed, initializes common PN533 state, finalizes setup, and registers NFC. Sending submits the OUT URB and waits for completion, then submits either response URB directly or ACK URB depending on protocol type. ACK completion validates ACK and then submits response URB. Response completion wraps bytes in an skb and calls `pn533_recv_frame()`. Abort sends ACK and kills the IN URB except for ACR122U, which avoids broken responses from cancellation.

## Dependencies
Uses Linux USB core, bulk URBs, completions, NFC core, skbs, and PN533 common APIs.

## Integration points
USB ID table maps known readers to `PN533_DEVICE_STD`, `PN533_DEVICE_PASORI`, or `PN533_DEVICE_ACR122U`. ACR122 integrates through custom frame ops and a power-on CCID command before common setup. Standard devices use PN533 ACK/response framing.

## Risks
Synchronous waiting for OUT completion occurs in send path, so context must allow blocking. ACR122 abort limitations mean cancellation semantics differ by device type. URB buffer ownership is split between allocated IN buffer, skb-owned OUT buffer, and cached ACK buffer; cleanup must avoid use-after-free or leaks.

## Test/build signals
Build requires USB and PN533 core. Runtime signals include successful endpoint detection, ACR122 power-on when applicable, firmware-version setup, valid ACK then response sequencing, and clean disconnect killing/freeing URBs.
