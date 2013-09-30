[19:22] <sinak> okay, so, agenda: https://internet-taskforce.etherpad.mozilla.org/2
[19:22] <sinak> First thing: Who is in charge of minutes?
[19:22] <sinak> I reckon someone can just volunteer each time, anyone fancy it?
[19:22] <mkhandekar> i can do it
[19:23] <karissamck> cool
[19:23] <sinak> Cool!
[19:23] <sinak> What is an IRC operator?
[19:23] <pinwale> The person in charge of the this IRC channel.
[19:23] <pinwale> We should have someone take of the channel.
[19:23] <sinak> ah, any chance someone remembers who set it up?
[19:24] <sinak> hmm, i
[19:24] <sinak> i'm not sure i'm good enough at irc to be useful at that.
[19:25] <pvnick> im not sure whether we need an operator. really just good for setting the title and kicking people out of the room
[19:25] <karissamck> yeah
[19:25] <sinak> ah gotcha, yeah we should be good on that front
[19:25] <karissamck> What's the agenda for the meeting?
[19:25] <sinak> https://internet-taskforce.etherpad.mozilla.org/2
[19:25] <sinak> Feel free to edit and add stuff
[19:26] <sinak> Okay, so I think it's generally nice to have a time limit. Helps keep things focussed. One hour maximum seems good to me (and we can always end early). How does that sound?
[19:26] <karissamck> Great.
[19:26] <mkhandekar> ok
[19:27] <pinwale> yep. we should breeze through agenda items.
[19:27] <eli0s> sure
[19:27] <sinak> :)
[19:27] <sinak> Okay, and I think each person can talk about any agenda items they've added.
[19:27] <pinwale> yep.
[19:28] <sinak> First one is taskforce website though, and I've been thinking about that for a little while. Thomas and I were thinking of doing some work on it tonight.
[19:28] <sinak> I think using a template seems the easiest way to go, I found one that's okay, but I wasn't in love with:
[19:28] <sinak> http://earth.pinsupreme.com/index.html#
[19:28] <sinak> it's a bit over-complicated, but we could maybe strip it down, or alternatively just find something else
[19:29] <sinak> main reason i chose it was that it is one of the few templates that supports bootstrap 3
[19:29] <sinak> (the css animations drive me a bit crazy)
[19:29] <eli0s> We've already done some work on this one on our github
[19:29] <sinak> oh i didn't realize
[19:29] <pinwale> yeah, there seen to some duplication in our attempts. I also made a really basic one here: https://github.com/tfrce/taskforce.is/branches
[19:30] <eli0s> lol, bob and I were doing one here http://tfrce.github.io/taskforce/
[19:30] <sinak> Can someone really quickly explain to me the reason for using octopress? I've never quite understood why it's helpful (or more helpful than something like jekyll). Is it to get things like LESS/SASS etc set up easily?
[19:31] <sinak> (and jekyll-blogging, i guess)
[19:31] <karissamck> I'd be happy with using a template or something. Octopress is nice because you have complete control over the front-end without the extra cruft of wordpress, but it has the ease of creating blog posts using markdown and it works out of the box
[19:32] <eli0s> It's like jekyll+github pages
[19:33] <eli0s> with rake tasks
[19:33] <sinak> gotcha, i've always used jekyll, so i'm just a bit unfamiliar, happy to give it a try though
[19:34] <pinwale> okay, who is going to be on the taskforce.is website deveoplement?
[19:34] <sinak> ah there are some new bootstrap 3 templates to consider:
[19:34] <sinak>  https://wrapbootstrap.com/theme/the-story-flat-business-template-WB05N1SL7
[19:34] <sinak>  https://wrapbootstrap.com/theme/grove-responsive-business-theme-WB09B7SFK
[19:34] <sinak>  https://wrapbootstrap.com/theme/metro-mania-no.1-metro-bootstrap-theme-WB07F9G8L
[19:35] <sinak> thomasdavis and i are in for sure. anyone else?
[19:35] <pinwale> anyone else interested, please add your name to the People Assignments in the agenda: https://internet-taskforce.etherpad.mozilla.org/2
[19:35] <eli0s> I am. I've done http://tfrce.github.io/taskforce/
[19:36] <sinak> cool, lets just add our names to the doc if interested, and we can coordinate afterwards
[19:37] <sinak> next agenda item is "email setup" - want to elaborate on what you meant by that pinwhale?
[19:38] <pinwale> ah, yes. If we could get some core member with emails, it'll be easier to ask companies/people to donate services.
[19:38] <eli0s> cool, so @taskforce.is emails?
[19:39] <pinwale> yeah. right now, I have to send a bunch of stuff to try an establish my membership, etc..
[19:40] <pinwale> It might be a bit premature, but it is something to think about.
[19:40] <sinak> yeah, that'd be handy. i think we can get a free single-user google apps account (thomasdavis did this for stopwatching.us, though i'm not exactly sure how), and then forward them to our gmails, and use gmail's send-as feature.
[19:41] <mkhandekar> is there a general tf email address?
[19:41] <sinak> i think ideally we point our nameservers at cloudflare and do it from there. i have a cloudflare account and am happy to pay for it, anyone interested in doing the legwork of switching things over?
[19:42] <sinak> if not, we can leave it open and ask one of the taskforce members to do that.
[19:42] <pinwale> where is the dns hosted right now?
[19:43] <sinak> https://www.isnic.is
[19:43] <pinwale> ah, we also have to talk about passwords.
[19:44] <pinwale> haha, you fixed my spelling while I was typing.  :D
[19:44] <sinak> Okay, so since no one's stepping up to the plate, lets add that as a to-do and ask the group to perhaps step up
[19:44] <sinak> :)
[19:45] <eli0s> It's just forwarding incomming email to gmail and tell gmail about it
[19:45] == karissamck [~karissamc@108-238-241-32.lightspeed.austtx.sbcglobal.net] has quit [Quit: karissamck]
[19:46] <sinak> yeah, need to point mx servers at google first though
[19:47] <sinak> Okay, unless there's anything else there, next agenda item is password sharing.
[19:47] <sinak> We've been trying out using Meldium (they gave us a free account), and then there's also an encrypted dropbox database that jdunck set up.
[19:48] <sinak> Problem with Meldium is that you can't actually see the passwords, you can just use them to login to different accounts.
[19:48] <sinak> Lastpass may also work for this - does anyone have suggestions at all?
[19:48] <sinak> I'd love a better solution if we could find one
[19:48] <pinwale> is not seeing the password a problem?
[19:49] <sinak> it is for things like ssh passwords for rooting into servers, for example
[19:49] <pinwale> ah. yeah.
[19:49] <sinak> though maybe there's a way of adding services they don't support?
[19:49] <sinak> yeah they have a "custom app" option ...
[19:50] <sinak> okay sweet, in that case lets stick with it
[19:50] <pinwale> cool.
[19:51] <sinak> okay, so a to-do item for me is to add folks to it
[19:51] <sinak> cool
[19:52] <sinak> Next up, Stopwatching.us rally ...
[19:52] <sinak> So we launched the site, which was awesome.
[19:52] <eli0s> Who's planning the rally?
[19:52] <sinak> the stopwatching.us coalition, which is mostly being led by EFF, Free Press, Restore the Fourth, and Demand Progress
[19:53] <sinak> also ACLU
[19:53] <sinak> They also want some sort of online component for the day the rally is occurring, I think Ismail, you've been in touch with them?
[19:54] <pvnick> if i could say something about the rally, as someone who held a restore the fourth rally in my town (which was awesome, but overall nationwide turnout was honestly fairly disappointing) and who will be driving 12 hours to get to DC, im very discouraged at our prospects for a successful rally
[19:54] <pvnick> just based on the reactions ive seen recently to new nsa stories and to attempts to advertise the rally on hacker news and reddit
[19:55] <pvnick> but its something i really, *really* want to see succeed
[19:55] <pinwale> yeah, a bit. RestoreThe4th was tossing around some ideas. I think the biggest thing is to create an effective call the legislator tool.
[19:56] <sinak> yeah, i'm with you on that. right now we're at about 2400 signups, which is okay, but not amazing. likely only a third or so of those will show up,
[19:56] <eli0s> same, are there organizations that can bring a lot of people?
[19:57] <sinak> any thoughts on how to help promote the rally? a couple of ideas on my end: 1) us helping with outreach and press. this is something they haven't been very good at. we could create a list of pages on facebook with lots of likes to target, and also press we want to have write about the effort. 2) doing outreach to startups, getting them to do things like sponsoring busses to DC.
[19:57] <pinwale> does stopwatching.us have a PR person?
[19:57] <sinak> yeah, the company that does PR for wikileaks is helping out
[19:58] <sinak> but they've done a ungreat job so far
[19:58] <pinwale> uh, they kinda suck then. can you get me in contact?  This is where haveing a taskforce.is email would really help in contacting journalists.  :)
[19:59] <sinak> and having a website :)
[19:59] <eli0s> and organizers. It would be really great to convince other organizations to participate.
[19:59] <pinwale> I can take over the PR and contacting journalists. I have a list that i can go off of.
[19:59] <sinak> that'd be great ismail
[20:00] <pinwale> Second, how involved are the other coalition members?
[20:00] <sinak> i have a pretty decent list too, about 1500 or so tech/politics journalists, but it's all about personal connections, and reaching out multiple times
[20:00] <mkhandekar> We could set up a google doc with a timeline for outreach
[20:01] <pinwale> if the ACLU is involved then they should be able to get a lot of people. Who's out contact at the ACLU?
[20:01] <sinak> the other coalition members are mostly along for the ride. reddit is pretty involved, as are a few others, but mostly led by about 10 core people.
[20:01] <sinak> actually they can't really. they said they could get maybe 50 to 100 people to come, but that they're not great at driving turnout, which quite surprised me.
[20:02] <mkhandekar> very surprising
[20:02] <pinwale> hmmm, I find that weird. We need to press on the the other coalition members to tell their member about the rally.
[20:02] <sinak> so rainey from eff is working pretty hard on that
[20:03] <sinak> but really uptake is pretty limited there, i think we need a better way to reach mainstream people and get them to attend
[20:03] <sinak> so things like getting musicians and speakers is pretty key, and they're working on that
[20:03] <pinwale> can you get me in contact with rainey. I think I'll work on the PR and outreach from now on.
[20:04] <sinak> yeah, i'm happy to do that. rainey might not be the right person, but i'll make sure you get connected with whoever's best.
[20:04] <eli0s> If we can get some of the occupy organizers to support  us on their facebooks/twitters they still have a lot of readers and I've had positive experience with them  in the past
[20:04] <pinwale> yep.
[20:04] <pvnick> occupy sounds like a good idea. what about tea party?
[20:05] <sinak> yeah, we're in touch with them, and i think they're lightly involved. reaching out again seems like a good idea.
[20:05] <pinwale> they should be able to bring out a bunch. what that Koch group? Freedomworks?
[20:05] <pvnick> my congressman - ted yoho - is big against the nsa. ill try reaching out to him fwiw
[20:06] <sinak> we can definitely ask groups like freedomworks to tweet/facebook message, possibly even email their lists
[20:06] <sinak> they biggest target would be avaaz
[20:06] <pinwale> okay, sinak get me in contact with the right people and I'll work on the PR/outreach/etc. next item...
[20:06] <sinak> they have a tonne of members, and we're reaching out to them
[20:06] <sinak> okay
[20:07] <sinak> and if anyone else has ideas for driving turnout, please please email me, i'd love to hear them :)
[20:07] <sinak> okay, so next up is platform tools
[20:07] <sinak> i created a little list here:
[20:07] <sinak> https://hackpad.com/Projects-r33rqn6BTvI
[20:08] <pinwale> uhh, it's blank?
[20:09] <sinak> hmm
[20:09] <sinak> shouldn't be?
[20:09] <sinak> try refreshing?
[20:10] <sinak> We can talk through some of these now, but I suggest our main discussion should be figuring out how to get more people involved in this stuff.
[20:11] <pinwale> still blank. I'm waiting for the verification email.
[20:11] <sinak> hmm, you shouldn't need a link to view.
[20:11] <sinak> is it working for others?
[20:11] <mkhandekar> works for me
[20:11] <eli0s> It's fine for me
[20:12] <pinwale> got it working in firefox.
[20:12] <pinwale> good to go!
[20:12] <eli0s> get people involved in taskforce or do you mean in general advocacy?
[20:12] <sinak> I mean getting involved with building some of these tools I think
[20:13] <sinak> I was thinking maybe setting up some sort of project management system might be quite useful, so people can see the current status of projects and what needs to be done. I also like the idea of sending around a weekly email that lists everything people have worked on (both campaigns and tools) and with requests for help.
[20:13] <eli0s> that's a good idea
[20:13] <sinak> And finally, I think it might be useful to have product people  mockup what each of these things should look like, both in terms of a basic UI and how the functionality should work.
[20:13] <sinak> Then coders can jump in and do the building.
[20:14] <mkhandekar> i like those ideas. i have to apologize for backing out of cfaa again.
[20:14] <sinak> I think basically we just need some sense of "process"
[20:14] <pinwale> this from a previous agenda item, but we need to make rally.stopwatching.us the the main page.
[20:14] <sinak> ah yeah, that's right pinwhale, i'm working on that separately though, we're just finalizing the approvals necessary to make that happen.
[20:15] <pinwale> good. that a major loss of visitors.  :)
[20:16] <sinak> But I think we need some sort of defined process for how projects move forward, and how folks can get involved.
[20:16] <sinak> And it should run from someone suggesting a new tool through to its launch and then subsequent maintenance
[20:17] <sinak> And include stuff like how to setup hosting for a new project, etc.
[20:17] <eli0s> how about we make a guide containing our protocalls?
[20:17] <sinak> i think that seems good, perhaps in github wiki?
[20:17] <eli0s> yeah
[20:18] <sinak> maybe i can throw together a draft and get input from everyone at next week's irc meeting?
[20:18] <pinwale> sounds good!
[20:18] <sinak> cool, also, paul, do you want to give a quick update on the email tool?
[20:19] <sinak> sorry, i should mention you by irc name -> pvnick
[20:20] <pvnick> sure! so i think the guys in charge of the project originally are in the middle of defining  all of the house members, while the senators are all complete
[20:21] <pvnick> i can look into seeing if they would be helped again by another (or a modification of the original) javascript bookmarklet to help defining those
[20:22] <pvnick> and on the implementation side, im trying to get the server up and running, but unfortunately progress is really slow on that because i dont know a lick of ruby and it uses a really old rails version
[20:22] <pvnick> ie the part that actually takes the data files and sends the email
[20:22] <sinak> gotcha. someone with more ruby experience might be able to help with that, there's a bunch on the list. if you want, shoot me an email and i can pick a couple of them and email them asking for help?
[20:23] <sinak> but your call, if you're enjoying figuring it out, happy to leave you working on it
[20:24] <pvnick> ill make a note to do that. school and work has been really tough recently, but id like to push to get something working, especially so we can tie it in to the rally somehow
[20:26] <pvnick> if we want to do that
[20:27] <mkhandekar> I'm on berlin time, and crashing - anyone want to take over minutes?
[20:27] <eli0s> sure
[20:27] <pinwale> It's up to you, but getting help and it always good.  :)
[20:27] <mkhandekar> thanks eli
[20:27] <sinak> yep, that sounds good nick. i think it'd be particularly useful for the cfaa campaign actually.
[20:28] <sinak> okay, i think that about wraps it up, anything else before we end for the day?
[20:28] <eli0s> I'll just copy the text  or should the  minutes be more formal?
[20:28] <pvnick> lol, btw, names paul, but 90% of the time people call me nick
[20:28] <sinak> ah good to know :)
[20:28] <pinwale> uh, if I could present my little proposal. that be cool.  :)
[20:28] <mkhandekar> well i think most of the notes are in the ether pad - so they should be fine
[20:28] <sinak> oh yeah!
[20:28] <sinak> do it!
[20:28] == sinak [~Adium@199-241-200-36.PUBLIC.monkeybrains.net] has left ##rritf []
[20:28] <pvnick> oops lol
[20:28] <pinwale> sinak: cool!
[20:29] <eli0s> good night everyone
[20:29] == sinak [~Adium@199-241-200-36.PUBLIC.monkeybrains.net] has joined ##rritf
[20:29] <pinwale> errr... Just one more item.  :)  I'll be quick.
[20:29] <pinwale> http://cl.ly/image/211a2l0V2k41
[20:30] <pinwale> This is my proposal for an online hub to make clicktivism actually matter.
[20:30] <mkhandekar> this is really great, esp the stat goals - ability to see how much you've helped a campaign
[20:30] <eli0s> nice
[20:31] <pinwale> It was something that came out discussions with Ben from restore the 4th.
[20:31] <mkhandekar> one of the things that prevents people from participating is "i am just one person, its ok if i don't contribute, someone else will"
[20:31] <sinak> i think in terms of technical scope, the passive engagement seems really doable, the active stuff seems quite a bit harder. gamification would be awesome, but might be quite hard to achieve in the timeframe.
[20:32] <pvnick> i think it would make keith alexander proud :)
[20:32] <pvnick> mission control center
[20:32] <sinak> :)
[20:32] <eli0s> what will we do with the taskforce site?
[20:32] <pinwale> yeah that's what I thought. But it'll be a good base to build for future campaigns.
[20:33] <pinwale> I think the taskforce site will be something to just advertise out group.
[20:33] <sinak> what do you mean eli?
[20:34] <sinak> yeah +1 pinwhale, i think it'll be for advertising the group and we've done.
[20:34] <sinak> pinwhale, i'm down to help with design stuff for project banana :)
[20:35] <pinwale> cool! I name all my little ideas after fun little names.  :)
[20:35] <sinak> i'd recommend limiting the featureset as much as possible though, otherwise it might get hard to get it built in time.
[20:36] <sinak> do you need anything else from the group in the nearterm for the project?
[20:36] <pinwale> yep, this was more of an aspirational tool.
[20:36] <sinak> would be pretty awesome, i agree :)
[20:37] <pinwale> Right now, it up to other people if they like and have the technical means to build it.  I'd be happy to support a team though.
[20:37] <eli0s> Which are we going to be continuing from regarding our duplicates?
[20:38] <pinwale> eli0s: duplicates?
[20:38] == pinwale [~pinwale@dynamic-acs-72-23-101-94.zoominternet.net]
[20:38] ==  realname : The User
[20:38] ==  channels : ##rritf
[20:38] ==  server   : card.freenode.net [Washington, DC, USA]
[20:38] == End of WHOIS
[20:39] <pinwale> I'm gonna work on the draft proposal for Project Banana a bit more and then I'll formally introduce it into mailing list.  :)
[20:39] <sinak> sounds good pinwhale!
[20:39] <sinak> okay, we're running way late. let's wrap this up!
[20:39] <mkhandekar> pinwale, would love to brainstorm the active engagement part of it
[20:39] <sinak> thanks everyone :)
[20:40] <mkhandekar> goodnight for now
[20:40] <sinak> someone want to email the group with the minutes?
[20:40] <pinwale> in the meantime: please send any feedback--good or bad--to jadunis@614a.com
[20:40] <mkhandekar> sure - is the format its in now
[20:40] <mkhandekar> is that ok?
[20:40] <pinwale> yep.
[20:40] <sinak> yep!
[20:40] <sinak> cool, enjoy what remains of your weekends all!
[20:41] <eli0s> which repo are we using for the taskforce site?
[20:41] <pvnick> im signing off, good night :)
[20:42] == pvnick [188825e6@gateway/web/freenode/ip.24.136.37.230] has quit [Quit: Page closed]
[20:42] <eli0s> good night
[20:42] <pinwale> eli0s: I don't think we have made a choice yet.
[20:43] <eli0s> ok,
[20:43] <pinwale> anyways, check the agenda and coordinate with the taskforce team.  :)
[20:43] <eli0s> :]
[20:44] <pinwale> https://internet-taskforce.etherpad.mozilla.org/2
[20:44] <pinwale> hope that helps! Have a great weekend everyone!
[20:45] <eli0s> enjoy what's left of it!
[20:46] <pinwale> oh, and thank you mkhandekar for writing the minutes!
[20:46] <mkhandekar> no prob :) night!
[20:47] == mkhandekar [~mkhandeka@88.128.80.2] has quit [Quit: mkhandekar]