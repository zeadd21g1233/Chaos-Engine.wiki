Want To Know How To add Note Type Take This Tutorial

first Go To Note.hx

And Find This Line
![ScreenShot_20230215152308](https://user-images.githubusercontent.com/95078441/219039279-09adc105-7f41-4dd5-8baa-7301669c93d6.jpeg)

add NEW case in Notestyle Like That

![ScreenShot_20230215152516](https://user-images.githubusercontent.com/95078441/219039763-12592bb0-43a6-4a39-add2-b8dcb42916b2.jpeg)

I call it Danger


Now go to Charting State

Go to styles var and noteTypeList

and add Your Note Name in This Two

like That:
![ScreenShot_20230215152900](https://user-images.githubusercontent.com/95078441/219040591-21d1e612-c667-4ca4-ad82-0473bfacd08c.jpeg)

and Now You Can Use Your Note Type oh Wait Dont Forget To add Effect for note

Go To PlayState

Iwant To Make Danger Note So Im Go To GoodNoteHit Function

Something Like That:
![ScreenShot_20230215153302](https://user-images.githubusercontent.com/95078441/219041535-7b38d59c-b623-493c-a01f-79ee68808a59.jpeg)

Now You Need To Make It Unmiss to not get miss 

Go To this line

if(n != null)
{
goodNoteHit(daNote);
boyfriend.holdTimer = daNote.sustainLength;
}

This For Botplay

Change it to
if(n != null && daNote.noteStyle != 'Danger') //Avoid Botplay Press It
{
goodNoteHit(daNote);
boyfriend.holdTimer = daNote.sustainLength;
}

and Change That
}else {
	goodNoteHit(daNote);
	boyfriend.holdTimer = daNote.sustainLength;
}

To
}else {
        if (daNote.noteStyle != 'Danger')
	goodNoteHit(daNote);
        
	boyfriend.holdTimer = daNote.sustainLength;
}

And Now Lets Make That For Player

go to miss Function

inside if (!boyfriend.stunned)

add

if (daNote.noteStyle != 'Danger')
{


after updateAccuracy();

add 

}
Like That
![ScreenShot_20230215173143](https://user-images.githubusercontent.com/95078441/219073787-d377ef07-321c-401b-8147-71110b16a257.jpeg)

and Go to 

{
   health -= 0.075;
   vocals.volume = 0;
   if (theFunne)
	noteMiss(daNote.noteData, daNote);
}

change it to 
									{
                                                                             if (daNote.noteStyle != 'Danger'){
                                                                                health -= 0.075;
										vocals.volume = 0;
										if (theFunne)
											noteMiss(daNote.noteData, daNote);
                                                                             }
									}

do that to next one

                                                                    if (daNote.noteStyle != 'Dangar')
                                                                    {
                                                                        health -= 0.075;
									vocals.volume = 0;
									if (theFunne)
										noteMiss(daNote.noteData, daNote);
                                                                     }

								}
							}

							daNote.visible = false;
							daNote.kill();
							notes.remove(daNote, true);
		
Like That:
![ScreenShot_20230215173525](https://user-images.githubusercontent.com/95078441/219074852-b6f0b108-97a3-4ef3-b711-996c478c120b.jpeg)

and go to --else if (mashViolations > 2)--

change

health -= 0.04;

to
if (daNote.noteStyle != 'Dangar'){
health -= 0.04;
}

now Should Be Done i Hope This Tutorial Helpful



