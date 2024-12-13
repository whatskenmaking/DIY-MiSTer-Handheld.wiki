> **Please Note** - These instructions are in-progress. While the complete list of steps is summarized below, there are some details missing. I'll be filling in those details over the next couple of days following the launch of the overview video.  
> //Ken

## Step 1: Prepare the Controller
1. Open the Super Famicom controller and remove the PCB.
2. Desolder the connector and shift register(s)
3. Cut the PCB using the provided 3D cutting template. 
   - Snap the PCB into 4 pieces; keep the left, right, and bottom-center pieces.
4. Scrape the solder mask off traces for buttons and ground connections using a scratch pen in the following locations:
 	- ABXY PCB:	![alt text](images/abxy_solder_mask_scraped.png)

	- Start/Select PCB: ![alt text](images/st_sel_solder_mask_scraped.png)

	- D-Pad PCB: ![alt text](images/dpad_solder_mask_scraped.png)

---

## Step 2: Program the Pro Micro
1. Install the Arduino IDE and set the board to "Arduino Leonardo."
2. Download the `DMHController` folder from the `code` folder the GitHub repository.
3. Open the `.ino` file and upload it to the Pro Micro.

---

## Step 3: Assemble the Right Controller
1. Attach the ABXY button PCB and the Start/Select PCB to the flat side of the right controller bracket using double-sided tape. The holes in the bracket should align with the holes in the PCB.

![alt text](images/right_pcbs_attached_to_bracket.png)

2. Insert the Pro Micro MCU into the other side of the bracket

![alt text](images/pro_micro_mounted.png)

3. Tin the exposed traces that you scratched off earlier, and solder wires to them with the following colors:
	- X Button: Blue
	- Y Button: Green
	- A Button: Red
	- B Button: Yellow
	- R Button: White
	- Common (Ground): Black

4. Wrap the wires around the bracket, cut them to length, and solder them to the appropriate pins on the Pro Micro:
	- Pin 16: X Button (Blue)
	- Pin 8: Y Button (Green)
	- Pin 15: A Button (Red)
	- Pin 14: B Button (Yellow)
	- Pin 10: R Button (White)
	- GND Pin: Common (Black)

5. Attach the Start/Select PCB to the right controller bracket, below the ABXY PCB, using double-sided tape:

[TODO INSERT PHOTO]

6. Connect the common traces by soldering a small piece of jumper wire:

[TODO INSERT PHOTO]

7. Solder wires to the traces that connect to the buttons:
	- Start: Blue
	- Select: Green
	- Common: Black

8. Wrap the wires around the bracket, cut them to length, and solder them to the following pins on the Pro Micro:
	- Pin 4: Select (Green)
	- Pin 6: Start (Blue)
	- GND Pin: Common (Black)

9. Insert the speaker into the front shell, below the opening for the Start/Select buttons. It should be a tight fit, but the pressure will hold the speaker into place. Make sure the speaker wires are oriented towards the screen opening in the shell.

10. Place the colored buttons from the SFC controller into the front shell, and place the rubber dome on top of them.
![alt text](images/abxy_buttons.png)

11. Slide the Right shoulder button into place, and insert the metal pin into the post on the shell.
![](images/right_shoulder.png)

12. Place down the rubber Start/Select button pad
![alt text](images/start_select_pad.png)

13. Place down the right controller bracket, so that the PCBs are lined up with the rubber button pads, and afix it with screws.
![alt text](images/right_bracket_attach.png)

14. Insert the small Right Shoulder Button rubber dome into the vertical channel on the case, and then insert the PCB so that it's sandwiched vertically between the controller bracket and the vertical channel.
![alt text](images/insert_r_shoulder_pcb.png)
---

## Step 4: Assemble the Left Controller
In this step, use single-stand, 30 AWG wire. Make sure the wire you solder to the PCB is around 30cm long - it needs to be long enough to reach to the other side of the case with some room to spare so you can work with it.

1. Place the small 3D-printed system buttons into the 3 small holes in the front shell.

2. Press the 3 tact switches into the holes. It should be a tight fit.

3. Solder wires to the tact switches in the following configuration:
[TODO INSERT DIAGRAM]

4. Direct the wires towards the screen opening, and use a little bit of hot glue to hold them in place. Be sure to cover the legs of the tact switches with hot glue as well - this will reinforce the wires at the solder joint, minimizing the liklihood that they'll break off the button legs.
![alt text](images/hot_glue_system_buttons.png)

5. On the d-pad PCB, tin the exposed traces that you scratched off earlier, and solder wires to them with the following colors:
	- Up Button: Blue
	- Down Button: Yellow
	- Left Button: Green
	- Right Button: White
	- L Button: Red
	- Common (Ground): Black
![alt text](images/dpad_wires_soldered.png)

6. Insert the speaker into the d-pad side of the shell, with the speaker wires oriented towards the screen opening.

7. Drop the plastic d-pad button into the front case, and place the d-pad button dome on top of it.

8. Slide the Left shoulder button into the shell, and insert the metal pin into the post to hold it in place.

9. Place the d-pad PCB face-down onto the rubber dome, so that the buttons line up correctly. The screw posts on the front shell should guide the PCB into the correct location.
![alt text](images/d-pad-pcb-in-place.png)

10. Use 3 screws to afix the left controller bracket to the shell, on top of the d-pad PCB. The bracket will hold the PCB in place and cover the tact switches for the system buttons.

11. Add the rubber dome for the Left shoulder button, and insert the small Left shoulder button PCB in a similar manner to the right one.

12. Route the 5 wires from the d-pad PCB across the shell, using the channel above the screen opening. Cover the channel with a piece of tape to prevent the wires from coming out.

13. Trim down the wires to an appropriate length, and solder them to the Pro Micro MCU in the following configuration:
	- Pin A0: Up Button (Blue)
	- Pin A1: Down Button (Yellow)
	- Pin A2: Left Button (Green)
	- Pin A3: Right Button (White)
	- Pin 9: L Button (Red)
	- GND Pin: Common (Black)
---

## Step 5: Install the Screen
1. Attach the HDMI ribbon cable to the angled HDMI connector, and then carefully fold the ribbon cable back 180 degress, so that it touches the back of the connector's PCB.

2. Use some kapton tape around the connector and the ribbon cable to keep the cable folded back and in place.

3. Trim down the female JST XH connector, so that the black wire is ~35mm and the red wire is ~25mm in length.

4. On the LCD screen, solder the black wire of the JST XH cable to capacitor sitting between the ICs behind the micro USB ports. First, add a little bit of solder to the side of the capacitor that's closest to the micro USB ports and be careful not to bridge the capacitor when you solder on the wire.

5. Solder the red wire of the JST XH cable to casing on the micro USB port. Be careful to ensure that you don't accidently solder the wire to any of the pins on the connector - only the casing.
![alt text](images/screen_jst.png)

6. Plug the HDMI connector into the screen; it needs to attached before you drop the screen into the shell.
![alt text](images/hdmi_in_screen.png)

7. Place the screen in the shell. The mounting holes for the screen, should line up with the 4 holes in the in shell.
![alt text](images/screen_in_shell.png)

8. Place the screen bracket over the screen. This bracket will keep the screen in place, and also provide mounts for the FGPA dev board and the various other modules needed for the handheld to function.
![alt text](images/screen_bracket_in_place.png)

9. Secure the screen bracket in place with 4 screws.

---

## Step 6: Prepare the USB Hub
1. Using a pry bar, pry open the shell of the USB 2.0 hub, and remove the U-shaped PCB.
![alt text](images/usb_pcb-removed.png)

1. Use your soldering iron to heat up the solder joints that connect the uplink port to the PCB, and remove the connector. Set this connector aside for a moment - you'll need it again shortly.
![alt text](images/desolder_usb_uplink.png)

1. Next, you'll need to remove the two outward facing USB ports on the side of the USB hub board. What follows is the simplest method for accomplishing this. First, add some fresh solder to the connector's solder joints.
![alt text](images/add_solder_usb.png)

1. Grip the connector with a pair of pliers, and gently pull it away from the board, while running your soldering iron across the pins connectors. After a few seconds the connector should just slide right out.
![alt text](images/pulling_usb_connector.png)

1. Repeat the same process with the USB connector on the other side of the USB hub board. After you're done, you should only have the top 2 USB ports remaining on the board.
![alt text](images/depopulated_usb_hub.png)

1. Next, you'll need to trim off the bottom left edge of the PCB, between the bottom two pins. Start by scoring it with a hobby knife, and then cut it off with your cutters.
![alt text](images/trim_usb_board.png)

1. Take out the uplink connector that your removed earlier, and remove it from it's small grey shell. Then, desolder the short wires that are attached to its pins.
![alt text](images/remove_wires_from_usb_uplink.png)

1. Cut 4 new 30AWG stranded wires to ~100mm each, using the following colors: Red, Black, Green, and Blue. Solder these wires to the USB uplink connector in the order shown:
![alt text](images/new_wires_on_usb_uplink.png)

1. Position the wires at a 90-degree angle from the connector, and add a piece of heat shrink tubing to hold them in place. You can then set this connector aside; you'll be using it again shortly.
![alt text](images/usb_uplink_heatshrink.png)

## Step 7: Prepare the Power Switch
1. Solder 2 black wires to center power switch contact
1. Solder 1 green wire to other contact

## Step 8: Prepare Audio Amp Module
1. Remove headers and connectors from the PAM8403 module.

## Step 9: Install and Wire Modules
1. Install boost/charge module into shell, screw left side
1. Slide amp into the shell, next to the power module
1. Screw down
1. Install USB hub into shell
1. 2 red wires to +5 on boost controller
1. Attach 1 red wire to VCC on amp
1. Trim female JST connector for battery
1. Solder battery JST to battery terminals on charge controller
1. Install power switch with bracket
1. 1 middle wire from switch to amp ground
1. Green wire to boost ground
1. Audio wires to amp
	- INR - White
	- GND - Green
	- INL - Yellow
1. Audio wires to 3.5mm jack in screen - Green (closest to port), white, and yellow
1. bend back pins on 2x5 header
1. Crimp together and solder two upper left pins (1 &2)
1. Remove other pins (3, 4, 5, 10)
1. Place on GPIO, starting at 5th from the right with soldered pins outward from board
1. Other middle black wire from power switch to crimped pins on header
1. Other red wire from boost module to pin 9 on header
1. System buttons to header:
	- Pin 8: Green
	- Pin 7: Yellow
	- Pin 6: Blue
	- Pin 1/2: Black
1. Remove connector from QMTech, and crimp back pins
1. Secure with hot glue
1. Extend speaker wires and attach to amp

## Step 10: Wire the Controller USB Uplink
1. Attach wires to Micro USB connector - side w/ 3 pins - black, green, red. Other side - blue on left
1. Bend 90 degrees and heat shrink
1. Plug into Pro Micro
1. Trim and wire to closest USB pins where board was trimmed. Red (closest to the port), followed by Blue, Green, and Black

## Step 11: Wire USB Hub Uplink
1. Solder to same pins the uplink was disconnected from
1. Starting from left - red, green, blue, black

## Step 12: Install Dev Board
1. Add heat sinks to FPGA
1. Flip upside down and connect 2x5 header to GPIO 1, 5th pin from the right
1. Plug screen JST into board
1. Attach straight HDMI connector to ribbon and plug into dev board
1. Plug in USB uplink

## Step 13: Install NFC
1. Wire up USB-C connector
	- Center-left - green
	- Center-right - blue
	- other side - G - black
	- other side - V - red
1. Heat shrink
1. Add angled connector to NFC reader
1. Screw down NFC reader to case face down, with angled connector top and inwards
1. Plug USB-C cable into angled connector
1. Trim other end of cable and solder to the remaining USB port pins - Black (closest to port), green, blue, and red
1. Install USB hub cover and screw down

## Step 14: Battery
1. VHB tape in battery compartment
1. Place battery
1. Plug in battery

## Step 15: Back Shell
1. Attach NFC slot - 4 3mm screws
1. Place down back cover
1. Screw 4 dev board screws
1. Screw 4 outer case screws
1. Insert SD Card and enjoy!