### General
An _iButton probe_ is a device that enables easy connection to an iButton tag. iButton probes come in many forms, some have LED-indicator(s) with one or two colors. They have at least two wires: a data line and a ground. Other wires are for indicator LED(s). iButton probes with two-color LED-indicator usually have one bi-directional LED that changes color when polarity on two available LED-wires is reversed.

### No probe? No problem...
iButton probes are essentially just connecting the two parts of an iButton _cylinder_ to wires, so you can simulate a probe and setup like this:
- Connect the _flat circular surface_ of the iButton to an Arduino digital pin, this is the 1-Wire data line.
- Connect a 2200 Ω to 4700 Ω pull-up resistor between the 1-Wire data line and Arduino 5V pin.
- Connect the _side of the cylinder_ of the iButton to an Arduino ground (GND) pin.