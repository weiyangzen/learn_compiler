# Research: sources/linux/include/linux/mfd/ezx-pcap.h

## Purpose
This header describes the Motorola EZX PCAP2 PMIC/audio/ADC/RTC/peripheral controller interface. It provides platform data, subdevice descriptors, register access APIs, interrupt mapping, ADC helpers, and extensive register/bit definitions.

## Important APIs/Data Structures
`struct pcap_platform_data` configures IRQ base, SPI config, GPIO, board init callback, and subdevices. `struct pcap_subdev` names child devices. APIs include `ezx_pcap_read`, `ezx_pcap_write`, `ezx_pcap_set_bits`, IRQ conversion helpers, asynchronous ADC conversion, and touchscreen bit setup. Constants cover 32 registers, 23 interrupts, regulator IDs, ADC banks/channels/timing, USB bus control, LEDs, and RTC masks.

## Control Flow
The parent PCAP driver registers subdevices, provides register access, maps PCAP interrupts to Linux IRQs, and services asynchronous ADC requests. Child flows read/modify/write PCAP registers or request ADC conversions and receive completion callbacks.

## Dependencies
The header expects kernel integer types and PCAP core definitions. It avoids direct includes, so consumers must include suitable Linux headers before using `u8` and `u32`.

## Integration Points
Regulator, ADC/touchscreen, RTC, LED/backlight, audio, USB, and power-button code integrate through this shared PCAP interface.

## Risks
PCAP registers are 25-bit payloads with address and operation bits in a 32-bit frame; incorrect packing can address the wrong register. ADC bank/channel selection and touchscreen mode bits are tightly coupled.

## Test/Build Signals
Build signals are EZX child drivers compiling against the shared accessors. Runtime signals include valid IRQ mapping, ADC completion callbacks, correct RTC reads, and expected regulator/LED behavior.
